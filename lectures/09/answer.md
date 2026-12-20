# Lecture 09 Answers

## Environment

- Environment used: open-quri on Codespaces (my fork of `matsuolab/open-quri`, commit `bcb2649`)

- Model used in open-quri: `gpt-5.6-luna`
  
  ```text
  [versions]    model=gpt-5.6-luna  prompt=761a034bdf7d
  ```
  
  The Google Drive link for the course indexes returned 404, so I could not get `aie-index-gemini.zip` and used `aie-index-openai.zip` instead. My API key is for an OpenAI-compatible gateway provided by my university, so `OPENAI_BASE_URL` was set as a Codespaces secret next to `OPENAI_API_KEY`. The gateway serves `gpt-5.6-luna` through the Responses API, but it does not serve `text-embedding-3-large`, so `vector_search` could not embed the question. To keep vector search working, all 9,307 chunks in `index.sqlite` were re-embedded with `bge-m3` (1024 dimensions), the only embedding model on the gateway, and `OPENAI_EMBEDDING_MODEL` in `apps/demo-api/src/infrastructure/embeddings.py` was changed to match. The materials, blocks and chunk texts are the same as in the distributed index. Only the vectors are different.
  
  This setup stayed the same for every run below, so the before and after comparisons are fair. However, my vector search results may be different from runs with the official index.

## Questions and ratings

I wrote 20 questions that I can check by opening the materials: 5 about numbers or deadlines, 6 about procedures or commands, 4 that combine two lectures, 4 about conditions, and 1 that the materials do not cover. Each question was sent in a new thread.

I rated each answer against the required content from the materials, not against the exact wording:

- ○: all the required content is there, and nothing in the answer is wrong.
- △: the main point is right, but a required detail is missing, or an extra claim is wrong.
- ×: the main point is wrong, or there is no answer.

I asked every question in English, so a correct answer written in Japanese gets △, because I cannot use it without a translation tool.

The Run 1 column is the first run with the original settings. The Run 2 column is the second run after the one change described below (`top_k` from 5 to 3). The notes are for run 1, and the questions whose rating changed in run 2 are explained under Change and comparison.

| #   | Question                                                                                                        | Run 1 (top_k=5) | Run 2 (top_k=3) | Brief note (run 1)                                                                       |
| --- | --------------------------------------------------------------------------------------------------------------- | --------------- | --------------- | ---------------------------------------------------------------------------------------- |
| 1   | What free-tier request limits did the course measure for gemini-3.5-flash-lite and gemini-3.8-flash?            | ○               | ○               | Both limits right (Lecture 2 exercise, p.8).                                             |
| 2   | What commands do I run to create the lec08 branch if I finished the previous lectures?                          | ○               | ○               | Sync fork and the four commands. The MLflow check is also on the slide.                  |
| 3   | How do LoRA and QLoRA differ?                                                                                   | △               | △               | 4-bit base and about 1/4 memory are right. NF4 and "70B on one GPU" are missing.         |
| 4   | Is the Lecture 7 homework complete if I do just one level?                                                      | △               | ×               | Four levels in order is right, but it adds an old "8 of 13 sessions" rule.               |
| 5   | When does final assignment submission open, and when is the deadline?                                           | ×               | △               | No answer: "An unexpected error occurred."                                               |
| 6   | In the Lecture 2 exercise, how do I prepare the Colab notebook before running it?                               | △               | △               | Save a copy and T4 are right. The "GPU not found" tip is missing.                        |
| 7   | How does the Lecture 3 app.agent differ from Lecture 1's app.ask?                                               | ○               | ○               | Plain LLM vs agent that calls `search_glossary`.                                         |
| 8   | Under what conditions does a Lecture 8 regression case fail the quality gate?                                   | ○               | △               | All four rules, and one failure stops the gate.                                          |
| 9   | In the Lecture 5 exercise, which materials does vector search cover, and how many pages does it return at most? | ○               | △               | Lectures 1 to 3, 214 pages, up to 5.                                                     |
| 10  | How do I run the ADK version of the agent for the Lecture 3 Advanced homework?                                  | ○               | ○               | Exact command, keep `app/` unchanged, ADK 2.0 warning.                                   |
| 11  | What single change can I make in the Lecture 4 Basic homework, and what in the Lecture 5 Basic homework?        | ×               | ×               | No answer: same error as Q5.                                                             |
| 12  | Can I do the final assignment as a team, and what do I have to submit?                                          | ○               | ○               | Individual only, PDF and a public Apache-2.0 repository.                                 |
| 13  | Until when can I submit homework late, and can I submit attendance surveys late?                                | ○               | ○               | 2027-02-01 08:00 UTC (17:00 JST), no late surveys.                                       |
| 14  | What is the difference between stage 0 and stage 1 of the Lecture 8 quality gate?                               | ○               | ○               | No LLM vs three LLM cases.                                                               |
| 15  | For the Lecture 6 Basic homework, which file do I edit and which files do I leave unchanged?                    | ○               | ×               | Only `app/mcp_server.py`.                                                                |
| 16  | What four things are exchanged in A2A, and how does its adoption compare with MCP?                              | △               | △               | The 24x gap is right, but the four items are not Agent Card, Message, Task and Artifact. |
| 17  | In the Lecture 8 exercise, how do I undo the STEP 2 edit and confirm it is undone?                              | ○               | ×               | `git restore`, empty `git diff`, run the gate again.                                     |
| 18  | What are the course completion requirements?                                                                    | ×               | ×               | Says 8 of 13 sessions. The current rule is 7 of 12 surveys and 7 of 11 homeworks.        |
| 19  | How do I add the quality gate workflow to GitHub Actions in the Lecture 8 Advanced homework?                    | ○               | ○               | All steps, including the separate Actions secret.                                        |
| 20  | What is the Lecture 9 homework?                                                                                 | ○               | ○               | Says the materials do not cover it and points to Omnicampus. Nothing invented.           |

Total: run 1 ○ 13, △ 4, × 3. Run 2 ○ 9, △ 6, × 5.

- Likely source of the issue:
  
  The most serious case was a problem in the materials. When I searched the index for the completion rule, I found it in three places. The Japanese section of the Student Guide has the current rule ("12回中7回" and "11回中7回"), but the English section of the same guide still says "8 sessions (out of 13 total)", and the Lecture 1 announcement (p.29) also says 8 of 13. I treat the Japanese section as the current rule because it excludes Lecture 10 as a special session, which matches the announcement at the end of Lecture 9, while "8 of 13" matches what was said in Lecture 1. For Q18, the trace shows that the announcement was returned together with only the note part of the Japanese section, so the numbers in the answer came from the announcement. For Q4, the English section of the Student Guide was returned, and the old rule came from there. The model was faithful to what it retrieved, so I think the fix belongs in the materials, not in the prompt.

- Failure categories and counts:
  
  - The agent hit the tool call limit and gave no answer (2: Q5, Q11). Stage: Retrieval, likely. The agent may call its search tools at most 6 times per question. When it reached that limit, the server log showed `UsageLimitExceeded: The next tool call(s) would exceed the tool_calls_limit of 6`, and the screen showed only "An unexpected error occurred." Both questions need one specific page or two lectures, so I think the searches kept missing the page and the agent kept trying new queries. These runs left no trace, so I could not see the queries, and that is why I wrote "likely".
  - Outdated text in the materials was used (2: Q18, and the extra claim in Q4). Stage: Materials, because the old rule is still in the indexed documents, and the model only repeated what it retrieved.
  - The answer left out or changed a detail from the right lecture (3: Q3, Q6, Q16). Stage: Retrieval for Q3, Undetermined for Q6 and Q16 (the lecture's label for cases where the trace does not show the cause). For Q3, all five vector results were the same "LoRA と QLoRA の違い" (difference between LoRA and QLoRA) slide from the Lecture 2 exercise material, in both the main version and the 予習用 (pre-study) version, so the lecture slides with NF4 and the 70B example (p.75 to p.77) never came back. For Q6 and Q16, the right lecture was cited, but I could not tell from the trace whether the exact sentence was in the returned chunks.

## Change and comparison

- One change you made: `top_k` from 5 to 3. `top_k` is the number of chunks that one search returns to the model. I changed it in both `SqliteKeywordRetriever` and `SqliteVectorRetriever` (`apps/demo-api/src/infrastructure/retrieval/sqlite_retriever.py`). The model, index, prompt and questions stayed the same.

- Questions compared: all 20 questions, each in a new thread.

- Before: `prompt=761a034bdf7d`, `top_k=5`. ○ 13, △ 4, × 3 (the Run 1 column above).

- After: `prompt=761a034bdf7d`, `top_k=3`. ○ 9, △ 6, × 5 (the Run 2 column above). The prompt did not change, so `prompt=` is the same in both runs.

- Differences, including any lack of change:
  
  14 questions kept the same rating. One improved and five got worse.
  
  - Q5 (× to △): this time the agent answered, but only with "end of January 2027" and "March 1, 2027", without the exact opening date, the noon deadline, or a citation.
  - Q4 (△ to ×): it now says that one level completes the homework, which is the Lecture 5 rule. The Lecture 7 slide was near the bottom of the five results in the first run, and it dropped out with three.
  - Q15 (○ to ×): it says to edit `app/mcp_servers.json` too. In the first run, the first two searches did not find the homework page either, but the agent searched two more times and found it. In the second run, it stopped after two searches and answered from the exercise slide "第6回で使うファイル" (files used in Lecture 6).
  - Q17 (○ to ×): it explains the `git revert` and push steps from the Advanced homework instead of `git restore app/agent.py` from STEP 3. Again, the first run found the STEP 3 page only in its third and fourth searches, and the second run stopped after two. This answer was also in Japanese.
  - Q8 (○ to △): the four rules are still right, but the answer was in Japanese.
  - Q9 (○ to △): Lectures 1 to 3, 214 pages and up to 5 are still right, but the answer was in Japanese.

- STEP 3 from the exercise (prompt change):
  
  I added one sentence to `_ANSWER_RULES`, the system prompt in `packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py`. It goes on the same line, right after the existing rule "If only partial or indirect evidence exists in the materials, hedge your answer and separate the material-grounded part from the general-knowledge supplement." The added sentence is:
  
  ```text
  Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement.
  ```
  
  Nothing else in the prompt changed. The original rule asks for a label only when the evidence is partial, and the new sentence asks for a label even when most of the answer is supported. `top_k` was back at 5. I resent Q2 (a procedure question) and Q1 as a control, each in a new thread.
  
  ```text
  Before  prompt=761a034bdf7d  Q2: Sync fork, 4 commands, MLflow version check   Q1: 15/min, 500/day; 5/min, 10-20/day
  After   prompt=fd20d1cf4c11  Q2: same content, no general-knowledge label      Q1: same
  ```
  
  `prompt=` changed, but both answers stayed the same. At first, I expected the MLflow check in Q2 to get a label, because I did not remember it from the slide. When I checked the index, it is step 3 on the Lecture 8 exercise p.7, so every step in the answer was in the retrieved chunks and nothing needed a label. The control answer did not get worse either. Afterwards, I reverted the edit.

## Homework

- Level: Advanced

- Hypothesis:
  
  In many traces, the five results from one search included copies of the same slide, from the main PDF and the 予習用 (pre-study) PDF. So I thought that keeping only three results would cut input tokens by about a third, because the returned chunks make up most of the input. I also expected that questions needing one exact page (Q1, Q9, Q13) would stay the same, and that questions needing two or more chunks (Q3, Q11, Q12, Q16) would be the first to get worse.

- Results:
  
  ```text
  Run 1 (top_k=5): {"Questions": 18, "Seconds": 139.5, "Input tokens": 286856, "Output tokens": 7867}
  Run 2 (top_k=3): {"Questions": 19, "Seconds": 147.9, "Input tokens": 222537, "Output tokens": 8244}
  ```
  
  These are the totals from the `jq` command in the task. "Questions" is the number of traces, "Seconds" is the sum of `elapsed_s`, and the token counts are the sums of `usage`. The two runs have a different number of traces, because errors leave no trace (Q5 and Q11 in run 1, only Q11 in run 2). On the 18 questions that worked in both runs, input tokens fell from 286,856 to 206,727 (about 28% less), while time (139.5 s and 141.0 s) and output tokens (7,867 and 7,942) stayed almost the same.
  
  | Run             | ○   | △   | ×   |
  | --------------- | --- | --- | --- |
  | Run 1 (top_k=5) | 13  | 4   | 3   |
  | Run 2 (top_k=3) | 9   | 6   | 5   |
  
  So the change saved tokens, but × increased from 3 to 5 and ○ fell from 13 to 9. By the rule of this task, it does not keep the quality, and I would not apply it.

- **Observations and questions:**
  
  - My hypothesis was only half right. The single-page questions kept the right content (Q9 dropped to △ only because of the language), but the questions whose content got worse were not the multi-chunk ones. They were Q4, Q15 and Q17. In Q4, the right slide was simply cut off. In Q15 and Q17, the agent stopped searching earlier than in the first run. In all three, the model did not say it was unsure. It answered confidently from a similar page, such as another lecture's homework rule or the Advanced steps instead of STEP 3. These answers look as good as the correct ones, so I think this kind of error is harder to notice than an error message.
  - Fewer results also changed the answer language. The open-quri system prompt says "detect the language of the latest user message and respond in that same language", and in the first run all 20 answers were in English. The lecture materials in the index are in Japanese, so with only three chunks the context was almost all Japanese. I think this sometimes outweighed my short English question. For a student who cannot read Japanese, this matters almost as much as a wrong detail.
  - Fewer results did not always mean fewer tokens. For Q8 and Q18, the agent searched four times instead of two, and the input tokens went up. When one search returns less, the agent sometimes makes up for it with another search.
  - `keyword_search` uses SQL `ILIKE`, which only checks whether the words appear in a chunk. So every hit has a score of 1.00, and the order among them is not meaningful. With only three slots, general sections of the English Student Guide (Tools, Use of Generative AI, Course Instructions) filled all of them for Q4 and Q5.
  - I think a better way to save tokens is to remove the duplicates first (the main and 予習用 versions of the same slide) and then cut the number of results. That way, the slots that are freed would go to different pages, not to copies.
  - The English section of the Student Guide in the index still has the old completion rule (8 of 13). Students who ask in English are more likely to get this section, so it may be worth fixing at the source.
  - **My question:** Since `keyword_search` gives every hit the same score, which hits the model sees depends on the order in the database. Would it be better to rank keyword hits (for example, by how many query words match), or to remove the 予習用 duplicates when the index is built?
