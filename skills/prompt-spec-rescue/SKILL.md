---
name: prompt-spec-rescue
description: Rescue an underperforming LLM prompt by turning vague instructions into checkable rules, before changing models or adding calls. Use for classification, extraction, triage or JSON-output prompts that score badly.
---

# Prompt spec rescue

Most broken prompts are broken specs. They never say what a correct answer looks like, so the model fills the gaps with its own guesses. Fix the spec first. Only reach for a bigger model, a chain of calls, or fine-tuning after a rewritten single prompt has been measured and still falls short.

## When to use

- A prompt that classifies, prioritizes, extracts fields, or returns structured output is scoring badly.
- Someone proposes a model upgrade or a multi-step chain to fix quality.
- Outputs contain invented values, inconsistent labels, or labels driven by tone.

## Procedure

1. **Run the baseline yourself.** Run the current prompt over every test case at least twice. Don't trust the brief's description of what's broken; read every failure.
2. **Sort the failures into buckets.** Typical buckets: invented or padded values, label driven by tone, missing edge-case rules, format errors. Count each bucket. The biggest bucket is the first fix.
3. **Find the sentence that causes each bucket.** Most failures trace to a rule that reads differently than intended (see "Rules that backfire").
4. **Rewrite each rule so it can be checked.** For every output field, say:
   - what counts as correct, in terms of the input's content
   - what to do when the input doesn't contain it (usually `null`)
   - the exact format (enum values, digits only, verbatim copy)
5. **Write the edge cases down.** For each label boundary that failed, add one short rule with a concrete example of each side.
6. **Re-run everything at least twice.** Report the range, not the best run. Keep the baseline result saved somewhere your harness can't overwrite.
7. **Only then consider architecture.** If the rewritten single call clears the bar, stop. A chain costs latency and money and needs to beat the one call to earn its place.

## Rules that backfire

| Written as | Model reads it as | Rewrite |
|---|---|---|
| "Include all fields" | Fill every field, invent if needed | "Copy each value exactly as written in the input. If it isn't there, use null." |
| "Use your best judgment for priority" | Whatever feels urgent | "Set priority by what is broken and its business impact. Ignore capitals, urgency words and threats." |
| "Extract the product name" | Normalize, expand or rename it | "Copy the product name verbatim. Don't expand, correct or add qualifiers." |
| "Count of affected users" | Any text near a number | "Digits only, e.g. 50. Null if no number is given." |

## Checklist

- [ ] Baseline run at least twice, every failure read
- [ ] Failures bucketed and counted
- [ ] Every field has a definition, a null path and a format
- [ ] Tone is explicitly excluded from severity or priority
- [ ] Edge cases written as rules with examples
- [ ] New prompt run at least twice, range reported
- [ ] Single call tried before any chain or model change

## Example

A support-ticket triage prompt on a small, fast model (priority, entities, drafted reply, JSON) scored 6/21 at baseline. The brief said "the JSON comes back broken", but every output parsed. The real failures were invented entities (12 of 14 failures) and priority driven by tone (an all-caps feature request rated P1 instead of P4).

Rewriting "include all fields" as "verbatim or null", and defining priority by impact with tone excluded, took it to 20/21 on the same model in one call. That beat what a three-call chain was expected to reach, and stayed inside the latency budget. Two runs of the same prompt scored 19 and 20, which is why you quote a range.
