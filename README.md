# Ask the Rulebook: NFL Rules Q&A

AI 301 (Natural Language Processing and Conversational AI), University of Tennessee, Fall 2026, Team 7: Kameron Santiago, Charlie Brannin, Lewis Hyams, Sam Toth.

**Project question:** Can we answer plain-English questions about NFL rules correctly, citing the Rule-Section-Article, using RAG on the 2026 Official Playing Rules of the NFL?

**Approach (Track 1, Search and RAG):** split the rulebook into one passage per Rule-Section-Article, embed the passages with gte-small, index them in FAISS, and send the top 5 to Qwen2.5-1.5B-Instruct with a grounded prompt. Baselines: BM25 keyword search, and Qwen with no passages. Answers are informational only; on-field officials make the actual rulings.

## What's in the repo

| Path | What it is |
|---|---|
| `AI_301_Final_Project_Team7_Code.ipynb` | The Colab notebook: extraction, passages, test set check, BM25, FAISS, scoring. The progress note is at the top. |
| `data/test_set.csv` | Our 20 test questions (16 answerable, 4 not) with answers and gold passage IDs |
| `DATA_NOTES.md` | Data source, license, passage structure, extraction issues, answer key, scoring rules |
| `results/` | Retrieval results tables saved by notebook section 11H |

## Data

The [2026 Official Playing Rules of the NFL](https://operations.nfl.com/the-rules/nfl-rulebook/) ([PDF](https://static.www.nfl.com/image/upload/fl_attachment/league/tqivdkzt9mu6wdgsh1ku.pdf)), published by NFL Football Operations. The rulebook is copyrighted, so neither the PDF nor the extracted passage text is in this repository. The notebook downloads the PDF from the official link each time it runs.

## How to run

1. Open the notebook in Google Colab.
2. **Runtime > Change runtime type > T4 GPU.**
3. In section 2, set `REPO_URL` to this repository's link (or upload `data/test_set.csv` when the cell asks).
4. **Runtime > Run all.** The first run downloads gte-small (about 70 MB). Section 11H downloads the results tables as a zip.

Main packages (pinned in the notebook's first cell): pypdf 5.1.0, rank-bm25 0.2.2, faiss-cpu 1.15.1, langchain 1.4.9, langchain-huggingface 1.2.3. Models: [thenlper/gte-small](https://huggingface.co/thenlper/gte-small), [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) (Sprint 2).

## Status

Checkpoint 1 (Nov 15): passages, test set, BM25 baseline and FAISS index are done.

| Retrieval (16 answerable questions) | hit@5 | hit@10 |
|---|---|---|
| BM25 keyword search (baseline) | 12 of 16 (75%) | 15 of 16 (94%) |
| gte-small + FAISS | 15 of 16 (94%) | 15 of 16 (94%) |

FAISS finds the right passage in the top 5 for all four questions BM25 misses (Q08, Q14, Q15, Q16) and misses one BM25 gets (Q13). Per-question results are in `results/`. The RAG answers and the no-passage Qwen baseline come in Sprint 2.

## AI use

We used AI assistants (Claude) to help draft and check code, the test set and documentation. Every answer and citation in the test set is checked against the 2026 rulebook, and all results come from runs of this notebook. Details are in the report's AI-use disclosure.
