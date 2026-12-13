# Lecture 08 Answers

## Exercise

<!-- Leave incomplete steps blank. -->

- STEP 1-3 decisions (pass / fail): STEP 1 pass, STEP 2 fail, STEP 3 pass
  
  ```text
  STEP 1  step1-baseline  instructions 28311a20723b  pass_rate 1.00  citation_rate 1.00  exit 0
  STEP 2  no-citations    instructions 189ff346c6ad  pass_rate 0.00  citation_rate 0.00  exit 1
  STEP 3  restored-retry  instructions 28311a20723b  pass_rate 1.00  citation_rate 1.00  exit 0
  ```
  
  I ran the exercise on my own PC (Windows) instead of Codespaces, with `gemini-3.5-flash-lite`. Stage 0 always showed "Changed since baseline: Tools". I think this comes from `make_quiz`, which I added to `app/tools.py` in the Lecture 03 homework, so it was expected. In STEP 2, the 35 tests still passed, and Stage 0 only noticed that the instructions had changed. Stage 1 then stopped the change because all 3 regression cases failed the Citation and Expected lecture rules.

- Why STEP 2 failed, based on the runs and traces:
  
  When I compared the two runs in MLflow, the only condition that differed was `instructions_sha` (`git_dirty` also changed, but it only shows that the change was not committed yet). The model, index, tools, and evaluation set were the same, but `citation_rate` dropped from 1.00 to 0.00. In the trace of the `no-citations` run, the `search_materials` span still returned results with `lecture` and `page`. For example, for the LoRA question, it returned Lecture 2, pages 52 and 51, which contain the answer. The Search and No search error rules also passed. So the evidence was there, but the answers only said things like "According to Lecture 01" without a page. The cause was deleting the citation instruction, not the search side.

- Notes:
  
  - My first STEP 3 run did not pass. `lec02-lora` failed the Citation rule, although the instruction was back. In the trace, the answer cited "(Lecture 2, pages 51–52)", which are the right pages, but the `CITATION` regex in `app/gate.py` accepts `p.` or `page` and not `pages`. After I ran it again, all 3 cases passed. The same code can give a different gate result, which matches the lecture's point that one run is not enough, and that rules check the format and not the meaning.
  - On Windows, Git converts line endings to CRLF, so `eval_set_sha` was different from the baseline and the gate also reported "Evaluation set" as changed. After I checked out `lec08_regression.jsonl` with LF line endings, this went away. A fingerprint that depends on line endings could cause false alarms when team members use different operating systems.

## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced): Advanced

- What you did:
  
  On my fork, I created `.github/workflows/gate.yml` on the `lec08` branch from the GitHub page and pasted `lectures/08/gate.yml` into it. The Actions tab showed "Get started with GitHub Actions", so nothing else was needed there. Then I added `GEMINI_API_KEY` as an Actions secret, separately from my local key.
  
  For the test, I made the branch `lec08-gate-test`, deleted the same citation line in `app/agent.py` as in STEP 2, and opened PR #7 from `lec08-gate-test` into `lec08`. After the check failed, I ran `git revert --no-edit HEAD`, pushed, and waited for the check again. At the end, I closed PR #7 without merging it.

- Results:
  
  ```text
  7727a0e  citation line removed   Stage 0 pass, Stage 1: 3 of 3 cases failed   -> X
  e03b5a4  revert (attempt 1, 2)   Stage 0 pass, Stage 1: lec02-lora failed     -> X
  e03b5a4  revert (attempt 3)      Stage 0 pass, Stage 1: 3 of 3 cases passed   -> OK
  ```
  
  With the citation line removed, Stage 0 passed with 35 tests and showed "Changed since baseline: Instructions, Tools". Stage 1 then failed all 3 cases on the Citation and Expected lecture rules, the step ended with exit code 1, and the PR page showed "All checks have failed". The result was the same as my local STEP 2 run, with the same instructions fingerprint (`189ff346c6ad`).
  
  The revert did not pass right away. In the first two attempts, only `lec02-lora` failed, although the code was the same as `lec08`. I ran this case 5 more times on my PC to see why. The model often cited it as "(Lecture 2, pp. 51–52)", because the answer is on two pages, and the `CITATION` regex does not accept `pp.` or `pages`. It failed 3 times out of 5, even though search returned both pages every time. The third attempt passed, and the PR turned green.
  
  One thing surprised me: even when the check was red, the "Merge pull request" button could still be clicked. The gate only reports a result, and it does not stop the merge by itself. To make it really block a change, I think the following settings are needed (based on the GitHub Docs pages on protected branches and code owners):
  
  - A branch protection rule (or ruleset) on `main` that requires a pull request and requires the `gate` status check to pass before merging.
  - A `.github/CODEOWNERS` file that names an owner for `/.github/`, `/app/gate.py`, and `/data/eval/`, with "Require review from Code Owners" turned on. `/.github/` also covers the workflow file and the CODEOWNERS file itself.
  
  The second point matters because a `pull_request` run uses the workflow and `app/gate.py` from the PR. A PR could remove Stage 1 or relax a rule and still get a green check, so changes to the gate need a person who did not write the change.

- Notes or questions:
  
  - The `[config]` line in Actions showed commits like `7c3ec3e`, not my commit `7727a0e`. A `pull_request` run checks the result of merging the PR into `lec08`, not the branch alone.
  - On Actions (Linux), the gate did not report "Evaluation set" as changed. This confirms that the difference on my PC only came from Windows line endings.
  - When the secret is missing, Stage 1 is skipped with only a warning, and the job is still green. So a green check alone does not prove that the regression cases ran.
  - I re-ran the job until it passed, but I think this is risky as a habit, because the same action would also hide a real problem that only appears sometimes. A better fix would be to accept `pp.` and `pages` in `CITATION`, in a separate PR that someone else reviews, not in the PR that is being tested.
  - **My question:** GitHub does not let me approve my own PR. In a repository with only one person, how should "Require review from Code Owners" be used without blocking every change to the gate?
