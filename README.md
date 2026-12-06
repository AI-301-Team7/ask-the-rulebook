# Ask the Rulebook: NFL Rules Q&A

AI 301 (Natural Language Processing and Conversational AI), University of Tennessee, Fall 2026, Team 7: Kameron Santiago, Charlie Branning, Lewis Hyams, Sam Toth.

**Project question:** Can we answer plain-English questions about NFL rules correctly, citing the Rule-Section-Article, using RAG on the 2026 Official Playing Rules of the NFL?

**Approach (Track 1, Search and RAG):** split the rulebook into one passage per Rule-Section-Article, embed the passages with gte-small, index them in FAISS, and send the top 5 to Gemma 4 (`gemma4:e4b`, run with Ollama) with a grounded prompt. Baselines: BM25 keyword search, and Gemma 4 with no passages. Design experiment: fixed windows of about 200 words instead of rule passages. (We switched the answer model from Qwen2.5-1.5B-Instruct to Gemma 4 on Nov 26, before any answers were scored.) Answers are informational only; on-field officials make the actual rulings.

## What's in the repo

| Path | What it is |
|---|---|
| `AI_301_Final_Project_Team7_Code.ipynb` | The Colab notebook, start to finish (submitted on Canvas as `AI301_FinalCode_Team7.ipynb`). The "Where Everything Is" table at the top maps each requirement to a section. |
| `data/test_set.csv` | The 20 test questions (16 answerable, 4 not) with the answer key: expected answer, required facts, and gold passage IDs |
| `DATA_NOTES.md` | Data source, license, passage structure, extraction issues, answer key and scoring rules |
| `results/` | Everything the notebook saves: retrieval results, the design experiment, both systems' answers, automatic checks, scoring sheets and the results tables. See `results/README.md`. |

## Data

The [2026 Official Playing Rules of the NFL](https://operations.nfl.com/the-rules/nfl-rulebook/) ([PDF](https://static.www.nfl.com/image/upload/fl_attachment/league/tqivdkzt9mu6wdgsh1ku.pdf)), published by NFL Football Operations. The rulebook is copyrighted, so neither the PDF nor the extracted passage text is in this repository. The notebook downloads the PDF from the official link each time it runs.

## How to run

There is one notebook; run it top to bottom.

1. Open `AI_301_Final_Project_Team7_Code.ipynb` in Google Colab.
2. **Runtime > Change runtime type > T4 GPU.**
3. **Runtime > Run all** (about 15 to 20 minutes). Section 2 clones this repository to get `data/test_set.csv`. The first run downloads gte-small (about 70 MB) and Gemma 4 (6.6 to 9.5 GB, section 14A).
4. Section 14G reads the filled scoring sheets from `results/` in this repository and builds the answer results table. Sections 14F and 14G download zip files of `results/`.
5. Section 15 starts the Gradio chat app and prints a temporary public link.

No API keys or accounts are needed.

**Versions** (recorded by the notebook in `results/run_settings.json`): Python 3.13, pypdf 5.1.0, rank-bm25 0.2.2, faiss-cpu 1.15.1, LangChain 1.4.9, langchain-huggingface 1.2.3, sentence-transformers 5.7.0, langchain-ollama 1.1.0, Gradio 6.32.0, pandas 2.2.3, NumPy 2.4.6, PyTorch 2.14.1. Models: [thenlper/gte-small](https://huggingface.co/thenlper/gte-small) for search, and [Gemma 4 E4B](https://ollama.com/library/gemma4) (`gemma4:e4b`, through [Ollama](https://ollama.com)) for answers. Settings: top 5 passages, temperature 0, 16,384-token context, answers capped at 300 tokens. The scoring sheets are shuffled with a fixed seed.

## Who built what

| Part of the notebook | Sections | Team member |
|---|---|---|
| PDF extraction, passage split, data checks, data card | 2 to 6A | Kameron Santiago |
| Hand check of 10 passages | 7A | Lewis Hyams |
| Check of the 2026 rule changes | 7 (1.7.1) | Sam Toth |
| Test set and answer key | 8, `data/test_set.csv` | Kameron Santiago |
| BM25 baseline | 10 to 11A | Sam Toth |
| gte-small embeddings, FAISS index and search, retrieval tables | 11C to 11H | Charlie Branning |
| Retrieval chart | 11I | Sam Toth |
| Design experiment (200-word windows) | 11J | Kameron Santiago |
| Scoring functions | 12 to 13A | Sam Toth |
| Gemma 4 on Ollama, grounded prompt, citation checks, both answer runs | 14A to 14E | Lewis Hyams |
| Scoring sheets and results table | 14F and 14G | Sam Toth |
| Gradio demo | 15 | Sam Toth |

## Results

All numbers come from the notebook outputs; the files are in `results/`.

| Method | Test items | Measure | Result |
|---|---|---|---|
| BM25 keyword search (baseline) | 16 answerable | hit@5 / hit@10 | 12 of 16 (75%) / 15 of 16 (94%) |
| gte-small + FAISS (our system) | 16 answerable | hit@5 / hit@10 | 15 of 16 (94%) / 15 of 16 (94%) |
| 200-word windows (design experiment) | 16 answerable | hit@5 / hit@10 | 14 of 16 (88%) / 16 of 16 (100%) |
| Gemma 4, no passages (baseline) | 20 | correct / cites gold / grounded | 6 of 20 (30%) / 4 of 20 / 4 of 20 |
| FAISS top 5 + Gemma 4 (our system) | 20 | correct / cites gold / grounded | 15 of 20 (75%) / 14 of 20 / 14 of 20 |

Answers were scored by one team member, so the two filled scoring sheets hold the same labels (see the note under section 14G).

## AI use

We used Claude (Anthropic) to help draft and check our code, the 20 test questions and answer key (which we reviewed against the rulebook), this README and DATA_NOTES, and our report drafts. Gemini in Google Colab fixed small typos in one code cell. ChatGPT (OpenAI) was used to format the report. The full acknowledgement is in our Technical Brief.
