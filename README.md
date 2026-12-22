# Procurement Bench V1: AI models on real procurement work

[![AI leaderboard for procurement](images/ai-procurement-leaderboard-procurement-bench.png)](https://procurementlab.org/en/models/)

Procurement Bench is the AI benchmark for procurement, published by [Procurement Lab](https://procurementlab.org/en/), an independent lab that measures how AI models perform on buyers' real work.

Version 1 tests 15 AI models on twelve long buyer tasks, in three families: contract management, negotiation and tenders. Each answer is graded criterion by criterion by an AI judge, and a human reviews its decisions. A task counts as fully right only if every criterion is met.

This repository holds the published results: the overall leaderboard, the results by task family and the results by task. The full pages are on the site:

- Leaderboard: https://procurementlab.org/en/models/
- Benchmark: https://procurementlab.org/en/procurement-benchmark/
- Contract management results: https://procurementlab.org/en/procurement-benchmark/contract-management/
- Negotiation results: https://procurementlab.org/en/procurement-benchmark/negotiation/
- Tenders results: https://procurementlab.org/en/procurement-benchmark/tenders/
- Methodology: https://procurementlab.org/en/methodology/

The same data is also on [Hugging Face](https://huggingface.co/datasets/ProcurementLab/procurement-bench-v1), [Kaggle](https://www.kaggle.com/datasets/procurementlabai/procurement-bench-v1-ai-benchmark-for-procurement) and [data.gouv.fr](https://www.data.gouv.fr/datasets/procurement-bench-v1-les-modeles-dia-sur-le-travail-reel-des-acheteurs) (French description).

## Leaderboard (V1)

| Rank | Model | Maker | Tasks fully right | Criteria right | Cost per task | Time per task |
|---|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra | OpenAI | 42% | 97.9% | $1.17 | 278 s |
| 2 | Claude Opus 5.5 | Anthropic | 33% | 95.8% | $0.88 | 241 s |
| 3 | Claude Opus 5.6 | Anthropic | 33% | 95.6% | $0.73 | 156 s |
| 4 | Claude Sonnet 5.6 | Anthropic | 25% | 94.3% | $0.38 | 134 s |
| 5 | Claude Sonnet 5.5 | Anthropic | 17% | 95.9% | $0.58 | 270 s |
| 6 | Gemini Helium | Google | 17% | 95.0% | $0.33 | 132 s |
| 7 | Mistral 5 Flash | Mistral AI | 17% | 95.0% | $0.028 | 212 s |
| 8 | GPT-6.2 Sol | OpenAI | 17% | 94.6% | $0.17 | 104 s |
| 9 | Gemini 4 Hydrogen | Google | 17% | 93.9% | $0.33 | 135 s |
| 10 | Mistral 5 Nano | Mistral AI | 17% | 93.8% | $0.014 | 139 s |
| 11 | Mistral Large 4 | Mistral AI | 17% | 90.1% | $0.082 | 234 s |
| 12 | Claude Fable 5.2 | Anthropic | 8% | 94.9% | $1.80 | 259 s |
| 13 | Claude Haiku 5.5 | Anthropic | 8% | 91.7% | $0.033 | 233 s |
| 14 | Gemini 3.8 Flash | Google | 8% | 83.1% | $0.090 | 130 s |
| 15 | GPT-6 Luna | OpenAI | 0% | 86.8% | $0.011 | 98 s |

Models are ranked by share of the twelve tasks fully right, then, on a tie, by share of criteria right.

## Files

| File | Content |
|---|---|
| [`procurement-bench-v1-leaderboard.csv`](data/v1/procurement-bench-v1-leaderboard.csv) | One row per model: rank, scores, cost and time. |
| [`procurement-bench-v1-results-by-task.csv`](data/v1/procurement-bench-v1-results-by-task.csv) | One row per model and per task (15 models, 12 tasks). |
| [`procurement-bench-v1-contract-management.csv`](data/v1/procurement-bench-v1-contract-management.csv) | Ranking for the contract management family, with its four tasks. |
| [`procurement-bench-v1-negotiation.csv`](data/v1/procurement-bench-v1-negotiation.csv) | Ranking for the negotiation family, with its four tasks. |
| [`procurement-bench-v1-tenders.csv`](data/v1/procurement-bench-v1-tenders.csv) | Ranking for the tenders family, with its four tasks. |
| [`procurement-bench-v1.json`](data/v1/procurement-bench-v1.json) | Everything above in one JSON file, with the results by family. |

## Columns

| Column | Meaning |
|---|---|
| `rank` | Position in the ranking. |
| `model`, `maker` | Model name and its maker. |
| `model_id` | Exact identifier of the model at its maker. |
| `release_month` | Month the model was released. |
| `tasks_fully_right`, `tasks_total` | Number of tasks where every criterion is met, out of the total. Not a whole number when a task has repeated runs. |
| `share_tasks_fully_right` | Share of tasks where every criterion is met. |
| `share_criteria_right` | Share of the answer key criteria met. |
| `cost_per_task_usd` | Average cost of a task, in US dollars, at the maker's list prices. |
| `time_per_task_seconds` | Average working time of the model per task, in seconds. |
| `task_code`, `task`, `family` | Task code (for example `PL-Contract-01`), its title and its family. |
| `fully_right` | 1 when every criterion of the task is met, 0 otherwise. With repeated runs, the value is an average. |
| `criteria_right_<task code>` | Share of criteria met on that task (family files). |

Shares are between 0 and 1.

## Method

- **Files.** Each task rests on a long file, with several documents, like the one a buyer would have on their desk. The files are built by a program, with fictional companies and people. They are new with each version: no model could have seen them before the test.
- **Request.** The model receives every document of the file and a written request, the same for every model. It writes a free-form note, as it would for a colleague.
- **Answer key.** For each task, the answer key is a list of criteria, frozen before the published runs. Values are computed from the file by the program that builds it, never typed by hand.
- **Grading.** An AI judge checks the criteria one by one. A human reviews its decisions both ways: a criterion wrongly refused is restored, a criterion wrongly accepted is removed.
- **Score.** A task only counts if every criterion is met: one omission, one wrong figure or one instruction not followed, and it is failed.
- **Cost and time.** Cost is computed from the tokens counted by each developer, at list prices, before tax; grading cost is not counted. Time is the model's working time per task, queue waits excluded.
- **Models.** Models are tested through their programming interface (API), in the exact version given in `model_id`.

Full methodology: https://procurementlab.org/en/methodology/

## What is not published

The content of the tasks, the files, the requests and the answer keys are not published: a published test soon ends up in the models' training data. Each task is only described by a general title, its family and its skills.

## Versions

Updated on 22 December 2026: 15 models (9 at first release), all tested on the same files. A new version brings new files. Scores from two versions cannot be compared directly.

## Independence

No ranked model developer funds the lab, and any sponsor is shown next to the results.

## Licence and citation

The published results are licensed under [CC BY 4.0](LICENSE). Cite Procurement Bench as follows:

> Procurement Lab (2026). Procurement Bench V1: AI models on real procurement work. https://procurementlab.org/en/procurement-benchmark/. CC BY 4.0 licence.

```bibtex
@misc{procurementlab_bench_v1_2026,
  author       = {{Procurement Lab}},
  title        = {Procurement Bench V1: AI models on real procurement work},
  year         = {2026},
  howpublished = {\url{https://procurementlab.org/en/procurement-benchmark/}},
  note         = {CC BY 4.0}
}
```
