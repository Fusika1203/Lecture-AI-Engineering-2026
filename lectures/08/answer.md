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
  
  When I compared the two runs in MLflow, the only condition that differed was `instructions_sha`. The model, index, tools, and evaluation set were the same. In the trace of the `no-citations` run, the `search_materials` span still returned results with `lecture` and `page`, and the Search and No search error rules passed. So the evidence was there, but the answers only said things like "According to Lecture 01" without a page. The cause was deleting the citation instruction, not the search side.

- Notes or questions:
  
  - My first STEP 3 run did not pass. `lec02-lora` failed the Citation rule, although the instruction was back. In the trace, the answer cited "(Lecture 2, pages 51–52)", which are the right pages, but the `CITATION` regex in `app/gate.py` accepts `p.` or `page` and not `pages`. After I ran it again, all 3 cases passed. The same code can give a different gate result, which matches the lecture's point that one run is not enough, and that rules check the format and not the meaning.
  - On Windows, Git converts line endings to CRLF, so `eval_set_sha` was different from the baseline and the gate also reported "Evaluation set" as changed. After I checked out `lec08_regression.jsonl` with LF line endings, this went away. A fingerprint that depends on line endings could cause false alarms when team members use different operating systems.
  - **My question:** in CI, should a failed case be retried once before the gate stops a PR, or does a retry hide real problems that only appear sometimes?

## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced):
- What you did:
- Results:
- Notes or questions:
