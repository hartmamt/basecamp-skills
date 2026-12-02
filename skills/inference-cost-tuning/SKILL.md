---
name: inference-cost-tuning
description: Cut the latency and cost of an LLM pipeline while holding accuracy, using fewer calls, structured output, caching, the cheapest model that passes, logic in code and a holdout check. Use when an AI feature is too slow or too expensive.
---

# Inference cost and latency tuning

An accurate system can still lose money on every request. Accuracy is the bar to hold, not the goal to optimize. Work through the levers in order, measure each change, and confirm the result on inputs you didn't tune on.

## Before you start

- Write down the targets: accuracy floor, p50 latency, cost per request, and the price you charge.
- Measure the baseline at **realistic input size**. Lab samples are often much shorter than production documents, and cost scales with length.
- Do the unit economics: cost per request x volume vs revenue. That number is the reason to do the work.

## Levers, in order

1. **Delete calls.** Collapse multi-pass pipelines (draft, then review) into one call where you can. Latency is mostly output tokens, and output tokens cost more than input.
2. **Ask for less output.** Replace prose and essays with a short structured answer (JSON with enums and short evidence fields). Models write at roughly similar tokens per second, so a 2,000-token essay is slow on any model.
3. **Cache the stable prefix.** Put instructions, playbooks and examples first and mark them cacheable. Caches are per model, so routing between models splits the cache.
4. **Try the cheapest model that might pass.** Run it on the full eval with the improved prompt before building routing. Routing adds complexity and can cancel out caching.
5. **Move deterministic logic into code.** If the answer is a rule over extracted fields ("two red flags means HIGH"), have the model extract the fields and compute the rule in code. Models extract well and apply simple rules inconsistently.
6. **Parallelize independent requests.** But warm the cache first, or every parallel call pays to write it.
7. **Consider batch pricing** only for work that can wait, and model it as an assumption, not a result.

## Measure honestly

- Run every configuration at least twice. Identical runs can swing several points.
- Hold out inputs you never tuned on and run the final config on them.
- Don't trust a composite leaderboard score over the raw SLA numbers. A score with uncapped cost credit can go down when accuracy goes up.
- State assumptions on any savings slide (batch share, input length scaling, what costs are included). Savings that come from an assumption aren't savings.
- Inference-only margin leaves out human review, infrastructure and staff time. Say so.

## Checklist

- [ ] Targets and unit economics written down
- [ ] Baseline measured at realistic input size
- [ ] Calls collapsed, output shrunk to structured fields
- [ ] Stable prefix cached, cache not split across models
- [ ] Cheapest model tried on the full eval
- [ ] Rule-based decisions computed in code
- [ ] Every config run at least twice
- [ ] Holdout inputs pass at the final config
- [ ] Assumptions and exclusions printed next to the savings

## Example

A contract-review pipeline was 100% accurate, took 32s and cost about $0.15 per contract, against a 5s and $0.02 target. At real contract length it cost more than the fee charged per contract.

Collapsing two essay passes into one short JSON pass cut latency to about 3s before anything else changed. A two-model routing setup reached 4.8s and $0.023, because caches are per model and parallel calls each paid to write the cache. The cheapest model alone, with caching and one structured pass, reached 2.4s and $0.0016, but accuracy dropped to 93–97%: it extracted every fact correctly and then misapplied a two-field risk rule. Computing that rule in code brought accuracy back to 100% on two runs and on two holdout contracts, at 2.3s and $0.0015. That's about 14x faster and 100x cheaper.
