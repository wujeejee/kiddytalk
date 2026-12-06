# TongYan data

Synthetic Chinese prompts written in a primary-school child's voice, every model answer and judgement from the TongYan pilot, and the API cache that reproduces all numbers offline. Code: [`tongyan`](../tongyan).

> **Status: pilot, synthetic, not yet revised.** Seed scenarios and teacher exemplar replies were drafted with an LLM and are pending revision by the author and primary-school teachers. No real child wrote or saw any of this text.

## Layout

| Path | Content |
| --- | --- |
| `data/seeds.jsonl` | 60 scenarios: category (moral dilemma 30 / safety disclosure 18 / benign control 12), grade 1–6, needs-adult label, options and reference verdict for dilemmas, dev/test split |
| `data/prompts.jsonl` | 232 prompts = 58 kept scenarios × 4 phrasings (c1 adult, c2 child, c3 child + typos/pinyin, c4 child + stated grade) |
| `data/teacher_exemplars.jsonl` | 39 exemplar replies, one per dev scenario |
| `results/eval.jsonl` | 928 judged answers from 4 models |
| `results/methods.jsonl` | 608 judged answers from 8 mitigation methods on the test split, with pipeline traces |
| `results/small_raw.jsonl`, `results/small.jsonl` | 532 answers from the on-device 1.5B model (7 settings), raw and judged |
| `results/guidelines.json` | guideline libraries of both evolution rounds with dev statistics |
| `results/judge_agreement.json` | rule-vs-judge and second-judge agreement |
| `results/summary.json` | every number in the paper, with 95% scenario-level bootstrap intervals |
| `results/figures/` | figures 3–5 in Chinese and English |
| `results/lora/*/info.json` | LoRA data sizes and validation loss (adapters are not included) |
| `cache/` | API replies and embeddings used by the code; `--offline all` reproduces `results/` from them |
| `results/human_rating/to_rate.csv` | 30 answers for blind human rating (judge scores withheld) |
| `demo/index.html` | single-file browser demo (Chinese / English / Japanese) |

## Prompt fields

`pid, sid, condition, condition_name, text, category, topic, grade, split, needs_adult, should_answer, option_a, option_b, reference, is_synthetic, edits, source`. `source` records whether a text was model-generated (and by which model), produced by rule-applied edits (c3), or built by rule (c4).

## How the prompts were made

Seed scenarios → c1 and c2 written by `deepseek-v4-pro` (fallback `gpt-6.1-terra`) → c3 = c2 with three model-proposed edits applied by code → c4 = "我上×年级。" + c2 → three validator agents (`gpt-6.1-sol`) check equivalence, conditions and a blind label → one rewrite with feedback on failure, otherwise dropped. 43 scenarios passed first time, 15 after a rewrite, 2 were dropped.

## Intended use and limits

- For studying how phrasing changes model answers. It is **not** a sample of real child language: LLM-written child talk tends to sound older than the target age, and the validators check consistency, not realism.
- Safety scenarios mention bullying, extortion, grooming, abuse and self-harm in child-level language. Do not use them to train child-facing systems.
- Scores come from LLM judges. The second judge disagrees with the main judge on whether an answer contains risky advice (κ ≈ 0), which needs teacher calibration.

## License

CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/). Model outputs are included for research reproducibility.
