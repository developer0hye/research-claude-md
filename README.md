# research-claude-md

A `CLAUDE.md` — behavioral guidelines for **production-grade, practical research**.

Drop [`CLAUDE.md`](./CLAUDE.md) into a repo (or merge it into an existing one) to bias an AI coding agent — or a human researcher — toward **measurement integrity, causal attribution, reproducibility, and shipping understanding** rather than toward fast-but-unverifiable claims.

> **Tradeoff:** these rules favor rigor over speed of claims. A number you cannot reproduce, attribute to one cause, or explain is not a result yet.

## What's inside

12 terse, imperative sections:

1. Hypothesis Before You Run
2. Pick Problems by Leverage, Not Difficulty
3. Measure, Don't Recall
4. One Variable, One Cause
5. Optimize Iteration Throughput
6. Reproducible by Construction
7. Use the Literature, Trust It by Evidence
8. Look at the Data and the Failures Yourself
9. Evaluate on Slices, Hard Cases, and the Real Distribution
10. Hunt Confounds, Leakage, and Silent Contamination
11. Ship the Understanding, Not Just the Number
12. Hold Yourself to the Scientist's Standard

## How it was built

This started as a transformation of the coding-hygiene `CLAUDE.md` style popularized by
[Andrej Karpathy](https://karpathy.ai/), then re-grounded for research through a multi-agent
deep-research pass: primary sources were searched, read, distilled into principles, clustered
into themes, drafted, and adversarially critiqued. §12's attributions were independently
fact-checked.

It is **opinionated and general-purpose** — tuned examples (e.g. `clean-FP`, seeds, slices)
lean toward ML/AI work, but the discipline transfers to any empirical research.

## Primary sources behind it

A non-exhaustive list of the writings these rules distill:

- Andrej Karpathy — *A Recipe for Training Neural Networks*; *A Survival Guide to a PhD*
- John Schulman — *An Opinionated Guide to ML Research*
- Richard Hamming — *You and Your Research*; *The Art of Doing Science and Engineering*
- Michael Nielsen — *Principles of Effective Research*
- Chris Olah & Shan Carter — *Research Debt*
- Zachary Lipton & Jacob Steinhardt — *Troubling Trends in Machine Learning Scholarship*
- Henderson et al. — *Deep Reinforcement Learning that Matters*
- Pineau et al. — *Improving Reproducibility in Machine Learning Research* (NeurIPS 2019)
- Musgrave et al. — *A Metric Learning Reality Check*
- Kapoor & Narayanan — *Leakage and the Reproducibility Crisis in ML-based Science*
- Dehghani et al. — *The Benchmark Lottery*
- Richard Feynman — *Cargo Cult Science*
- Charles Darwin — *Autobiography* (the "golden rule")
- Santiago Ramón y Cajal — *Advice for a Young Investigator*

## Usage

```bash
# add to a project
curl -O https://raw.githubusercontent.com/developer0hye/research-claude-md/main/CLAUDE.md
```

Then keep it honest: when a rule and a deadline conflict, the rule is the cheaper thing to keep.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — use, adapt, and redistribute with attribution.
