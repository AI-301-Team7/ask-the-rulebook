# Data Notes and Test Set — Team 7, "Ask the Rulebook"

Owner: Kameron Santiago (Data and Test Set Lead). Draft for Checkpoint 1, Nov 8 2026.

## 1. Source

- **Document:** 2026 Official Playing Rules of the National Football League (NFL Football Operations)
- **Landing page:** https://operations.nfl.com/the-rules/nfl-rulebook/ (the "2026 NFL Rulebook" page links the PDF below)
- **Direct PDF:** https://static.www.nfl.com/image/upload/fl_attachment/league/tqivdkzt9mu6wdgsh1ku.pdf
- **Checked Nov 8, 2026:** 91 PDF pages, about 3.8 MB. The cover says 2026 and the preface says the rules are for the 2026 NFL season.
- **Rules text:** PDF pages 8 to 77 (printed pages 1 to 70). Printed page = PDF page minus 7.
- **Left out of the passages:** front matter (cover, preface, contents, the list of 2026 rule changes), and everything after Rule 19 (penalty summary, official signals, foul codes, index). The team decided one record = one article, so these pages aren't articles. The 2026 changes list on the front pages names 6-1-3, 6-1-5, 6-1-6 and 19-2.

## 2. License and what goes in the repo

The rulebook is © 2026 NFL, all rights reserved. It's free to read but not openly licensed. Our plan:

- The PDF is **not** committed. The notebook downloads it from the official link every run.
- The extracted passage text (`outputs/passages_rule.jsonl`) is basically the whole rulebook, so it is **not** committed either. Anyone can rebuild it by running the notebook.
- What we do commit: code, `data/test_set.csv` (our own questions, our own paraphrased answers, rule numbers, and short fact terms), results tables, and this file.
- Class use: Dr. Kidane confirmed the team may use the 2026 PDF for this project (recorded Nov 15).

`.gitignore` should include:

```
*.pdf
outputs/
```

## 3. How a passage is built

One passage = one Article, identified as `Rule-Section-Article` (for example `4-6-5`). Each passage keeps: rule number and title, section number and title, article number and title, the text, word count, and the PDF page where it starts.

Two edge cases matter for citations:

- **Section-level text.** 39 passages are section text that isn't inside any article. Either the section has no articles at all (like 2-1 and 19-2, and most of the Rule 3 definitions), or it has intro text before Article 1 (like 15-2). Their ID is just `Rule-Section`, like `2-1` or `19-2`. So "Rule 19-2" in our proposal is already the complete citation, because Section 2 of Rule 19 has no articles.
- **Rule intro text.** Rule 14 has text before its first section, so it gets the ID `14`.
- **Items.** Some articles have Items (like 4-5-1, Item 1 "Timeouts Allowed"). We keep Items inside their article. They are not separate passages.

**Counts from our extraction:** 19 rules, 116 sections, 348 article passages, 388 passages total. We got the same 388 IDs from two different PDF readers (pdf.js in a browser and pypdf 5.1.0), which is a good sign the split is right.

## 4. Problems we found in the extraction (and fixes)

These are in the notebook's QA cell, so they show up again if anything changes.

| Problem | Where | Fix in notebook |
|---|---|---|
| pypdf breaks some heading words across two lines ("SEC" + "TION 1", "S" + "ECTION 2") | 1-1, 2-1, 7-2, 7-3, 7-5, 7-6 | `repair_split_headings()` glues them back. Without it, 6 sections merge into their neighbors and IDs like 7-1-1 show up twice. |
| Extra space before the period in one heading ("ARTICLE 3 .") | 12-5-3 (pdf.js) | Heading regex allows the space. Without it, 12-5-3 gets swallowed into 12-5-2. |
| Running footer glued into the text ("Rule 4" + "13") | every page | `strip_footer()` uses the printed page number |
| Bare page number at the bottom of the last rules page ("70") | 19-2 | same footer fix |
| Spaces before punctuation ("end lines .") and before hyphens ("two -minute") | many | `clean_text()` |
| Words split in the middle ("lega lly", "fie ld") | under 0.5% of words | **Not fixed.** Can't be fixed safely without a dictionary. It may hurt BM25 a little. If BM25 misses something weird, check this first. |
| Line-break hyphens in cross references ("14- 2-2-b") | a few | Not fixed in the text. The validator ignores it. |

The proposal says we check 10 rules by hand. Notebook section 7 prints a sheet for 10 passages: 7 known tricky ones (2-1, 4-6-5, 6-1-5, 8-5-4, 12-2-11, 12-5-3, 19-2) and 3 random ones. For each, open the PDF to that page and check the number, title, where it starts and ends, and that the penalty line is there. Results are recorded in section 7A: all 10 match the PDF.

## 5. Passage length (important for retrieval)

- Words per passage: min 3, median about 92, 90th percentile about 372, max about 1,170.
- **37 passages are over about 380 words**, which is roughly the 512-token limit for gte-small. Anything past that limit is cut off when the passage is embedded.
- 5 of our 16 gold passages are in that group: 4-5-1 (Q02), 6-1-6 (Q03), 6-1-3 (Q07), 8-2-1 (Q13), 12-2-11 (Q17).
- Worst case: in 12-2-11 (Roughing the Passer) the penalty line is about word 965 of 981, so the embedding never sees it.

This is Charlie's area, so these are suggestions, not decisions: put "Rule 12-2-11 Roughing the Passer" (number + titles) at the front of the text we embed, and keep the long articles in mind when we compare against 200-word windows in Sprint 3. Several of the penalty lines sit at the very end of long articles, which is exactly what the chunking experiment should show.

## 6. The test set (`data/test_set.csv`)

20 questions: **16 answerable, 4 unanswerable**. 9 easy, 11 challenging. Q01 to Q05 are the five items from our proposal, in the same order.

| Column | What it is |
|---|---|
| `qid` | Q01 to Q20 |
| `question` | Plain-English question |
| `answerable` | TRUE / FALSE |
| `difficulty` | easy / challenging |
| `answer` | Verified answer in our own words |
| `gold_citations` | Passages that state the answer. Hit@k counts if any of these is in the top k. Separated by `|`. |
| `related_citations` | Useful context (definitions, nearby rules) that does **not** contain the answer. Not counted. |
| `must_include` | Facts an answer needs to be scored correct |
| `check_terms` | Short fact terms the validator looks for inside the gold passage text |
| `support_summary` | What the rule says, paraphrased |
| `pdf_page` | PDF page where the gold passage starts |
| `from_proposal`, `change_2026` | Flags |
| `notes` | Conditions, traps, ambiguities |

### Answer key (short version)

| ID | Question | Answer | Citation | Diff. |
|---|---|---|---|---|
| Q01 | Penalty for delay of game? | Loss of 5 yards | 4-6-5 | easy |
| Q02 | Timeouts per team per half? | 3 charged timeouts (2 per regular-season OT period) | 4-5-1 | easy |
| Q03 | Can the kicking team declare an onside kick whenever it wants? | Yes, any time in the game, but it must tell the Referee before the play clock starts | 6-1-6 | chall. |
| Q04 | Can the league office help decide a disqualification when no foul was called? | Yes, if league officiating staff judge the act flagrant (from video) before the next legal snap or kick; 15-yard penalty if disqualified | 19-2 | chall. |
| Q05 | Should a team go for it on 4th and 2 from midfield? | Not covered (strategy) | none | easy |
| Q06 | Kickoff from the 50 ends in a touchback: where does the ball go? | The 20-yard line (2026 change) | 6-1-5 | chall. |
| Q07 | Receiving players required in the kickoff setup zone? | At least 9; at least 5 on the restraining line (6 if more than 9) | 6-1-3 | chall. |
| Q08 | How long is a quarter? | 15 minutes (four 15-minute periods) | 4-1-1 | easy |
| Q09 | Regular-season OT: does a first-drive TD end it? | No. Both teams get a possession; one 10-minute period; ties possible | 16-1-3 | chall. |
| Q10 | Time to snap between plays? | 40 seconds; 25 seconds after certain administrative stoppages | 4-6-1, 4-6-2 | chall. |
| Q11 | Points for a safety? | 2 | 11-1-2 | easy |
| Q12 | Replay challenges per coach? | 2; a third if at least one is successful; never a fourth | 15-1-1 | chall. |
| Q13 | Can the QB spike the ball to stop the clock? | Yes, right after the snap in one continuous motion; a delayed spike is intentional grounding | 8-2-1 | chall. |
| Q14 | Air pressure in a game ball? | 12.5 to 13.5 pounds (psi); ball weighs 14 to 15 oz | 2-1 | easy |
| Q15 | Offensive players required on the line? | 7 or more | 7-5-1 | easy |
| Q16 | DPI in the end zone: where's the ball? | First down at the defense's 1 (half the distance if the previous spot was inside the 2) | 8-5-4 | chall. |
| Q17 | Penalty for roughing the passer? | 15 yards and an automatic first down; disqualification if flagrant | 12-2-11 | easy |
| Q18 | Penalty for targeting in college football? | Not covered (NFL rules only) | none | chall. |
| Q19 | NFL salary cap for 2026? | Not covered | none | easy |
| Q20 | Fine amount for taunting? | Not covered (rulebook gives the 15-yard penalty, not fines) | none | chall. |

### How the answers were checked

1. Every answer was read against the 2026 rule text, extracted from the official PDF.
2. The split was done twice with different PDF readers (pdf.js and pypdf 5.1.0). Both gave the same 388 passage IDs.
3. The notebook validator (section 8) passed on the real PDF with pypdf: all 20 rows load, the 16/4 split is right, every gold and related citation exists, and every check term is found inside its gold passage.
4. For the unanswerable items we searched the text of Rules 1 to 19: "college", "high school", "NCAA", "targeting", "salary" and "$" never appear, and "fine" only appears in 17-2-3 (general Commissioner powers, no amounts).
5. **Still needed:** Kameron and Sam read each gold passage in the PDF (use `pdf_page`) and sign off. AI help was used to draft and cross-check this, so a human check is what makes it "ours."

### What we changed from the proposal

- **Q01, Q02, Q04:** answers and citations confirmed as written.
- **Q03:** "Yes, at any time" is right but incomplete. The rule also requires telling the Referee before the play clock starts. The answer key now includes that.
- **Q05:** unchanged.
- Nothing in the proposal was wrong. Q03 just needed the condition added.

## 7. Draft scoring rules (for Sam to finalize by Nov 11)

**Retrieval (BM25, semantic search, both chunking versions):**
- Score only the 16 answerable questions.
- Hit@5 = 1 if any `gold_citations` ID is in the top 5. Report it as a count and a percent ("12 of 16, 75%"). Also report hit@10 (sprint plan).
- Use `score_retrieval()` from notebook section 9 for every system so they're all scored the same way.

**Answers (no-passage Gemma 4 and RAG), all 20 questions:** (the answer model changed from Qwen2.5-1.5B-Instruct to Gemma 4, `gemma4:e4b`, on Nov 26, before any answers were scored)
- **Correct:** states every `must_include` fact and says nothing that contradicts the rulebook. Missing a fact = not correct (no partial credit in the headline number, but note it).
- **Unanswerable items:** correct only if the system says the rulebook doesn't cover it and doesn't invent a rule, number, or recommendation.
- **Grounded:** the cited Rule-Section-Article was in that system's retrieved passages **and** is in `gold_citations`. If it was retrieved but isn't gold, a scorer checks whether that passage really supports the answer. A correct abstention on an unanswerable item counts as grounded.
- **Citation format:** normalize "Rule 4, Section 6, Article 5", "Rule 4-6-5" and "4-6-5" to `4-6-5` before comparing.
- Two people score every answer separately (sprint plan), then talk through disagreements. Report how often we agreed.

## 8. Open decisions for the team

1. **Q01 strict gold.** 4-5-1 and 4-5-4 also mention a 5-yard delay penalty, but only for narrower cases. Right now only 4-6-5 counts. Keep it strict?
2. **Q10 has two gold passages.** Right now a hit counts if either one is retrieved, but the answer needs both numbers to be correct. OK?
3. **"Grounded" for the no-retrieval baseline.** If grounded means "cites a retrieved rule," the no-passage baseline scores 0 automatically, which makes our "beat the baseline" claim meaningless. Proposal: report three numbers for both answer runs: (a) correct, (b) correct + cites a gold rule, (c) correct + grounded (RAG only).
4. **"At least 2 questions above BM25."** I read this as: semantic hit@5 count is at least BM25's count + 2. Need to confirm before results come in so we can't move the goalposts.
5. **Embedding text.** Put the rule number and titles in front of the passage text? (Charlie's call; see Section 5.)
6. **Which splitter is official.** The sprint plan gives extraction to Lewis and splitting to Sam. This notebook has a working version that matches the counts above. We should pick one and use it everywhere so passage IDs line up with the answer key.

## 9. AI use log (for the disclosure)

- **Nov 8, 2026, Claude (Anthropic):** read our three project documents; pulled text from the official 2026 PDF; drafted the reference passage splitter and the QA and validation code; drafted the 20 questions and answer key; checked every answer and citation against the rule text; found the pypdf heading and footer problems; drafted this file and the scoring rules. Kameron reviews and hand-checks everything before it counts as final.
