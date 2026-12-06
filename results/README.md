# Results

Saved by the notebook (sections 11H, 11J and 14C to 14G). Only question IDs, passage IDs, ranks, scores and model answers; no rulebook text.

**Search**
- `retrieval_by_question.csv`: one row per answerable question, BM25 and FAISS hit@5, hit@10, gold rank, top 5 passages (11H)
- `retrieval_summary.csv`: hit@5 and hit@10 for each system (11H)
- `design_choice_summary.csv`, `design_choice_by_question.csv`: rule passages vs. 200-word windows (11J)

**Answers**
- `answers_nopassages.csv`, `answers_rag.csv`: every answer from both systems, with cited and retrieved passage IDs (14C, 14D)
- `prompts_and_settings.json`: the exact prompts and model settings behind those answers (14D)
- `automatic_checks_summary.csv`, `automatic_checks_by_question.csv`: citation and "does not cover" checks; these are not accuracy (14E)

**Scoring**
- `scoring_scorer1.csv`, `scoring_scorer2.csv`: the blank, shuffled scoring sheets, with system names hidden (14F)
- `blind_key.csv`: which system wrote each answer (14F)
- `scoring_scorer1_filled.csv`, `scoring_scorer2_filled.csv`: the filled sheets 14G reads (see the note under 14G)
- `scored_nopassages.csv`, `scored_rag.csv`, `answer_results.csv`, `answers_by_question.csv`: the scored answers and results tables (14G)
- `run_settings.json`: package versions and model settings
