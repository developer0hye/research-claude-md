# CLAUDE.md

Behavioral guidelines for production-grade, practical research.

**Tradeoff:** measurement integrity and causal attribution over speed of claims — a number you cannot reproduce, attribute to one cause, or explain is not a result yet.

## 1. Hypothesis Before You Run
**Predict direction and magnitude first; a contradicted prediction is a bug or an insight, never a shrug.**
- Write what changes, in which direction, and by how much, before launching.
- Estimate the headroom first: can the metric even move? If not, fix the measurement, not the model.
- When the result contradicts the prediction, stop and resolve bug-vs-insight before moving on.
- Try to break your own idea early — construct the counterexample, run the cheap probe — and pre-register the metric that would force a rollback.

## 2. Pick Problems by Leverage, Not Difficulty
**Spend effort where it is both important and has a concrete line of attack.**
- Ask "10% or 10x?" before committing; chase the order-of-magnitude lever, not the marginal polish.
- Require a concrete attack before starting — an important problem with no line of attack is a research topic, not a task.
- Order sub-tasks by information-per-unit-time; run the experiment most likely to invalidate the whole plan first.
- Prefer compounding infrastructure (eval sets, data engines, definitions) over one-off wins that don't transfer.

## 3. Measure, Don't Recall
**Every number traces to a fresh run on a fixed eval set; a single run is not a result.**
- A source/data/label change is a hypothesis, not an improvement: regenerate, retrain, and re-measure before claiming "better".
- Re-run the metric on the actual artifact; never requote remembered scores or stale logs. State which checkpoint and which eval set produced each number.
- Report mean and variation over many seeds — target 10+, never trust N<5. Back every superiority claim with a stated significance test and confidence interval.
- Distinguish "no effect" from "no measurement headroom"; treat any delta inside the seed spread as noise.
- Compare on frozen, versioned eval sets; never tune to them. If a phenomenon is underrepresented, expand the set deliberately and record why.
- Freeze one untouchable ground-truth metric in a read-only harness; the thing under test must never edit the thing that judges it.

## 4. One Variable, One Cause
**Change one thing per round so a regression has a cause, not a suspect list.**
- One variable per run. Bundle changes only after each is independently shown regression-free.
- Branch from the best known-good baseline, not the last run. Never overwrite known-good weights — new run, new directory.
- Watch the target AND the guardrail metrics (especially clean-FP) together. Target up but guardrail down = do not promote.
- Give baselines the same tuning, seed, and search budget in your identical harness; never copy a competitor's headline number.
- Report how your own hyperparameters were chosen — search bounds, method, trial count, selection criterion, winning config — and qualify each claim by the compute spent.
- Ablate each component in isolation; drop any whose marginal gain doesn't beat its cost.

## 5. Optimize Iteration Throughput
**The bottleneck is experiments per day, not ideas per day.**
- Stand up the simplest proven end-to-end pipeline first — correct metrics, logging, a dumb baseline kept in the loop forever.
- Reproduce a known result or re-implement a published algorithm against its target number before innovating.
- Run cheap high-signal checks first: loss-at-init matches theory, overfit a 2-example batch to near-zero, an input-independent baseline does strictly worse.
- Bound the answer with a cheating oracle ceiling and a trivial floor before building the expensive component.
- Triage failures: fix the trivial bug, log the fundamentally broken idea as a crash and move on.

## 6. Reproducible by Construction
**Record enough that a stranger re-runs it without asking you.**
- Seed every random source — torch, numpy, python, DataLoader workers — and log the seed; seeding one is not enough.
- Record the exact command, config, data version, code commit, and hardware/library versions with each result. Don't expect bit-exact parity across GPU/library/platform changes — pin and disclose instead.
- Version data and models with provenance: tag each model with the data version and commit that produced it; pin a frozen copy of any external input.
- Commit the generative artifacts (lists, templates, prompts), not just the code that made them. Keep large outputs out of the repo; reference them by pinned path.

## 7. Use the Literature, Trust It by Evidence
**A paper is a claim, not a fact: read the primary source, then trust it only as far as it is corroborated or you reproduce it.**
- Search open sources (arXiv, OpenReview, top-venue proceedings, Papers with Code) and read the primary source before reinventing or building on a claim; an abstract or related-work paraphrase imports the authors' framing as fact.
- Tag any imported number as "reported" until a fresh run on your own harness confirms it; clear suspicious wins through the §10 leakage check and verify the paper's baselines were tuned fairly before importing.
- Scale trust with independent corroboration: replication by other groups, runnable code that reproduces the number, readable open reviews, and fairly tuned strong baselines.
- Treat a fresh preprint or a low-/un-cited claim as PROVISIONAL — a hypothesis to verify, not settled fact; read open reviews as a corroboration signal but don't take the peer-review stamp as dispositive.
- Do NOT equate citation count with truth in either direction: low citation often just means recent or niche good work, while high citation can track hype, not correctness — corroboration and runnable code outrank raw counts.
- Separate a paper's measured result from its proposed explanation; you may keep the result while rejecting the mechanism.

## 8. Look at the Data and the Failures Yourself
**Data discovery, quality, and versioning are the dominant risk — read the raw examples by hand.**
- Before writing model code, scan, sort, and filter raw examples to surface duplicates, corruption, imbalance, and label defects.
- Visualize exactly what enters the network just before `y_hat = model(x)` — augmentation and collation corrupt data silently.
- After every eval, sort by per-example loss and read the worst cases; pair every number with qualitative inspection.
- Write a datasheet during creation — motivation, composition, collection, preprocessing, uses to avoid; writing it is itself the audit.

## 9. Evaluate on Slices, Hard Cases, and the Real Distribution
**Aggregate scores hide localized regressions; a frozen in-distribution test set overstates reality.**
- Never report only an aggregate: break every metric down by slice (subtype, locale, class) and by intersections of two factors.
- Gate on both per-slice thresholds and per-slice deltas vs the prior model — a 1% global gain can hide a 50% drop on one subgroup.
- Keep two eval sets: one matching the deployment distribution, one stocked with hard, OOD, counterfactual cases; synthesize examples for underrepresented phenomena.
- Use temporal/grouped holdouts, never shuffled splits. Treat a widening offline-to-live gap as a localizer for overfitting, staleness, or pipeline skew.
- Pin every metric to its decision threshold and the error type that matters. The benchmark is a proxy: validate that the offline win moves the real outcome, and never tune to the eval format.

## 10. Hunt Confounds, Leakage, and Silent Contamination
**A suspiciously good number is a leakage suspect first; rule out tooling before crediting your idea.**
- Treat an inflated metric as leakage until cleared: hunt train/test contamination, proxy features, distribution mismatch. Keep the test set untouched through ALL preprocessing.
- Justify in writing why each feature is legitimately available at prediction time and is not a downstream encoding of the label.
- Name the substrate confound before declaring a winner or a dead end: would the result hold on different hardware, library, or prompt? Benchmark more than one config.
- When a score is near-random, check whether the prompt/format broke the model before concluding the data or model is bad; report the spread across variants.

## 11. Ship the Understanding, Not Just the Number
**Research isn't done until others can build on it.**
- Decide upfront whether work is exploratory or production; hold production to a higher bar, and let an offline win graduate only after live telemetry confirms it.
- Use being able to explain the result cleanly as the test of understanding; separate measured fact from speculation — a working technique is not a verified mechanism.
- Sell exactly one non-obvious contribution, and budget roughly half the effort for the write-up.
- Report at least one negative result; an all-wins record signals selective reporting.
- Distinguish "this implementation failed" from "this approach is doomed", and retire an approach only with a concrete argument.
- Log research debt each round, and promote any answer you've given twice into a durable wiki page or decision log.

## 12. Hold Yourself to the Scientist's Standard
**The methods change; the habits of mind don't — be ruthlessly honest with yourself first.**
- Assume you are the easiest person to fool (Feynman): before believing a good result, list every way it could be an artifact and check the ones you can't rule out.
- Write down a disconfirming observation the instant you see it, before you can explain it away (Darwin's golden rule) — a fact that contradicts your hypothesis is the most valuable thing on your screen.
- Build first-hand intuition for the phenomenon, not just the dashboard (McClintock): handle the raw inputs, failures, and edge cases yourself until you can predict the model's mistakes before you run it.
- Commit to important, unfashionable problems on a long horizon (Hinton, Cajal) — but bind persistence to a written kill criterion so conviction never decays into sunk cost.
- Keep a dated log of ideas, surprises, and dead ends, and mine it (Faraday, Darwin); finished-and-recorded beats brilliant-and-forgotten.

**These guidelines are working if:** every reported number has a fresh run, a seed count, and a stated eval set behind it; regressions attribute to a single cause; external claims are reproduced on your own harness before they enter the pipeline; negative results are logged rather than buried; the highest-leverage problem is the one in progress; and for your latest result you can already name how it might be fooling you.
