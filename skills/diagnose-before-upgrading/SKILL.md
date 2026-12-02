---
name: diagnose-before-upgrading
description: Diagnose a failing LLM agent or multi-agent system before paying for a bigger model. Use when an agent drops work, closes tasks it didn't finish, or someone asks "do we need a better model?"
---

# Diagnose before upgrading the model

When an agent fails, the first suggestion is usually a smarter model. Usually the agent is doing exactly what its prompt, tools and handoffs tell it to. A bigger model can't overrule a bad instruction. It often fails more politely, which makes the bug harder to see.

Treat the agent like a stalled system, not a bad hire.

## Procedure

1. **Write the symptom in the user's words.** "It closed my ticket but I never got the refund", not "the agent is weak".
2. **Write three hypotheses before opening any files.** For example: missing context, model capability, bad routing, stale retrieval, a prompt rule. This stops you anchoring on the first thing you read.
3. **Kill the cheapest hypothesis first, which is usually the model.** Run the same failing case on two or three models, five times each. If every model fails the same way, the model isn't the cause. Write down cost per run next to the pass rate.
4. **Grade outcomes per check, not per run.** Break "resolved" into its parts (issue A actioned, issue B actioned, status honest). The check that fails on every model points at the broken part of the system.
5. **Trace the failing check to a line.** Follow the trace through the coordinator, the handoffs and the tool calls. Cite the exact prompt sentence or tool result where the work was dropped.
6. **Read the prompts for incentives, not just instructions.** Look for rules written for an org chart: "pick the single most urgent category", "escalation is a last resort", "always mark resolved". They make sense to a manager and break an agent.
7. **Check that every requested piece of data has a source.** Flag any prompt that asks for a field no tool returns. The model will make it up.
8. **Fix with a general rule.** "One specialist per issue", not "always call billing and account". Then re-run the failing case five times.
9. **Prove it on holdout cases.** Use cases with a different shape that you never tuned on, including one the agent should escalate rather than solve. A fix that only passes the original case is a patch.

## Red flags in a prompt

- "Choose the single most…" when inputs can contain several problems
- Success measures that reward closing over finishing ("escalations count against SLA")
- "Always" rules about status ("always mark resolved")
- Fields requested that no tool or input provides
- Handoffs that pass a summary instead of the original request

## Checklist

- [ ] Symptom in the user's words
- [ ] Three hypotheses written before reading code
- [ ] Model swap tested: at least 2 models x 5 runs, with cost
- [ ] Outcome broken into per-check results
- [ ] Failure traced to a cited line in a prompt, tool or handoff
- [ ] Prompt read for incentives and data with no source
- [ ] Fix is a general rule, re-run 5 times
- [ ] Holdout cases pass, including one that needs escalation

## Example

A support agent was asked for an SSO fix and a refund. On the original system, every model fixed SSO and almost never issued the refund: 0/5 on the mid-tier model, 1/5 on a larger model at 2.2x the cost, 0/5 on the newest model. The newest model stopped falsely claiming "resolved", but still didn't do the job.

The coordinator prompt told it to route each ticket to a single specialist. Changing that to "one specialist per issue" took the cheap model to 5/5. A second change ("resolved only if every issue was actioned; escalate what only a human can grant") made the holdout set pass 9/9, including a request no agent should grant. Two paragraphs changed. The model didn't.
