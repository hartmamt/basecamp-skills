---
name: agent-eval-builder
description: Build and run an eval suite for an LLM agent or prompt, with stacked code and LLM-judge graders, repeated runs and transcript review. Use when measuring, fixing or hill-climbing an agent's quality.
---

# Build an agent eval

An eval is a set of tasks, graders that check each task, and enough repeated runs to tell signal from noise. The graders and harness are code too, and they have bugs. Plan to debug them as much as the agent.

## Procedure

1. **Write tasks from real requests.** Cover the main jobs, the edge cases, and at least one request the agent should decline or say it can't do. Keep some tasks aside as a holdout you never tune on.
2. **Stack at least two graders per task.** One checks the answer. One checks how the agent got there (did it look the price up, did it call the tool). A single check can pass for the wrong reason.
3. **Pick the grader type by the answer set.**
   - Closed answer set (a known catalog, a number, an enum): use code. It's cheap, fast and never flaky.
   - Open world ("mentions nothing we don't sell", "compares fairly"): use an LLM judge.
   - Mixed task: split it. Check the number in code and judge only the open part.
4. **Grade the judge before trusting it.** Give it one known-good and one known-bad case for each criterion. Make each criterion atomic ("judge only this rule"). Read its reasons, not just its verdicts. Add a check that an empty answer doesn't pass ("every item is in the catalog" is true of zero items).
5. **Run each task several times.** Report pass^k (passed every run) next to pass@k (passed at least once). A customer-facing agent needs pass^k.
6. **Read the failing transcripts.** Check that the grader saw the same text the user would. For example, a harness that grades only the last text block will miss an answer split across tool calls.
7. **Fix with general rules and better tools, not answer keys.** Don't write the test's answer into the prompt. Prefer:
   - tool descriptions that say what the tool does and when to use it
   - error messages that help the agent recover (list valid options)
   - tools that make the right behavior the easy one (a cart-total tool that returns lines and total together)
8. **After each fix, re-read the failures even if the score barely moved.** A fix can change the kind of failure without changing the count.
9. **Confirm wins on a bigger sample.** With 10 runs, a one-point swing is noise. Re-run a winner on a second, larger sample.
10. **Report cost next to score.** Tokens per task before and after, so the owner can decide whether the trade is worth it.

## Grader traps

- String match passes because the word appears in a question, not an answer
- "All items valid" passes when there are no items
- A judge blends criteria and fails the wrong rule
- Path-based graders ("must call get_product then calculate") fail correct answers after you add a better tool. Grade grounding ("used a price tool"), not a call sequence.
- Two judge models with the same pass rate can disagree on a quarter of individual cases

## Checklist

- [ ] Tasks cover main jobs, edge cases, a decline case, and a holdout set
- [ ] Two or more graders per task (answer + process)
- [ ] Code for closed sets, judge only for open-ended checks
- [ ] Judge tested on known-good and known-bad cases, criteria atomic
- [ ] Every task run several times, pass^k reported
- [ ] Failing transcripts read, harness output checked against what the user sees
- [ ] Fixes are general rules or tool changes, holdout still passes
- [ ] Winners confirmed on a larger sample
- [ ] Token cost reported next to the score

## Example

A shopping agent on a small model had two tools with one-word descriptions. Asked for the total of 3 shirts and 2 belts, it made no tool calls and asked the customer what a shirt costs. Baseline: 11/25 over five runs. One multi-item task passed 1 run in 5, so a single run could have recorded it as working.

Giving the agent a store identity, real tool descriptions and error messages that list the catalog took it to 25/25, at 2.6x the input tokens. Later, hill-climbing one budget task, a 9/10 result turned out to be 12/20 on a bigger sample, and the fix that finally worked was a new tool, not another rule (16/20 with rules, then 19/20 twice with the tool). About half the work was fixing the eval, not the agent.
