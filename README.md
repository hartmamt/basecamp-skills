# Basecamp skills

Four Claude skills I wrote after working through the exercises at Anthropic's Partner Basecamp. Each one turns a lesson that kept coming up into a procedure Claude can follow: fix the system before you reach for a bigger model.

| Skill | Use it when |
|---|---|
| [prompt-spec-rescue](skills/prompt-spec-rescue/SKILL.md) | A classification, extraction or triage prompt scores badly and someone wants a bigger model or a chain |
| [diagnose-before-upgrading](skills/diagnose-before-upgrading/SKILL.md) | An agent drops work or closes tasks it didn't finish, and the question is "do we need a better model?" |
| [agent-eval-builder](skills/agent-eval-builder/SKILL.md) | You need to measure, fix or hill-climb an agent's quality with stacked graders and repeated runs |
| [inference-cost-tuning](skills/inference-cost-tuning/SKILL.md) | An AI feature is accurate but too slow or too expensive |

The examples in each skill are from my own runs: a triage prompt going from 6/21 to 20/21 on the same small model, a support agent going from 0/5 to 5/5 by changing two paragraphs of a coordinator prompt, a shopping agent going from 11/25 to 25/25, and a contract-review pipeline going from 32s and $0.15 to 2.3s and $0.0015 per document at the same accuracy.

## Install

**Claude Code:** copy a skill folder into `~/.claude/skills/` (for you) or `.claude/skills/` (for one repo).

```bash
git clone https://github.com/hartmamt/basecamp-skills
cp -r basecamp-skills/skills/* ~/.claude/skills/
```

**Claude.ai:** zip a skill folder and upload it under Settings > Capabilities > Skills.

## The video

Day 1 walkthrough: [Four broken AI systems. The fix was never a bigger model.](https://youtu.be/Qh_rTQdYQU4)

## Thanks

Thanks to [Intent Solutions](https://www.youtube.com/@IntentSolutionsio) (@IntentSolutionsio). I attended Basecamp with their team, and they got me access to the certifications.

## Note

These skills are written in my own words from what I learned. They don't contain workshop materials, notebooks, datasets or slides. This isn't an official Anthropic project.

## License

MIT
