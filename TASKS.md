# Tasks

## Course project (P16): finished

The original four-person course project was completed in November 2026. All nine runs
(zero-shot baseline, rank sweep r = 4, 8, 16, 32, 64, and data-size sweep N = 100, 250, 500, 775)
were trained and judged, and four raters scored 90 blind answers. The results are in
`results/summary.md` and `results/human/`.

| Member | Contribution |
|---|---|
| Pranjal Dubey | Zero-shot baseline, r=16 and r=4 runs, smoke test, coordination, README, abstract, data and tokenizer analysis, final assembly |
| Sunny Kumar | r=8 and r=32 runs, analysis script, results table and plots, results and conclusion |
| Shahid Ansari | r=64 and r=16 (N=100) runs, LLM judge script, evaluation method, judge vs human agreement |
| Ompal Yadav | r=16 (N=250, N=500) runs, blind human rating sheets, ratings script, error analysis, introduction and related work |

## Next version (maintained by Pranjal)

Findings from the course version that motivate the next steps:

- The best run (r=32) has a judge mean of 2.12 out of 5, against 1.63 for the zero-shot baseline.
- Ranks 4 to 64 are not statistically distinguishable.
- The Qwen2.5 tokenizer averages 1.09 characters per token on Hindi, so training loses 34% of response tokens to truncation at 1024 tokens.

Candidate directions (not yet chosen):

- [ ] Compare a base model with a better Hindi tokenizer (for example Sarvam-1) on the same split
- [ ] Add more and better Hindi instruction data, then repeat the data-size sweep
- [ ] Preference tuning (DPO) on top of the fine-tuned model
- [ ] Evaluate on a standard Hindi benchmark in addition to the LLM judge
- [ ] Merge, quantize and serve the best model in a small demo

## Working rules

1. Work on a branch per task, and merge into `main` through a pull request on this repository.
2. Keep results comparable: don't change the data split or the default hyperparameters in `src/train.py` without recording it.
3. For a training run, commit `results/<run name>.jsonl` and `runs/<run name>/run_info.json`. Adapters and checkpoints stay out of git (`.gitignore` handles this).
4. Run `python src/check_run.py <run name>` before committing a run. Every line must say PASS.
5. Never commit API keys. Read them from an environment variable.
