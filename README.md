# AI Use Case Scoping

A free [Claude](https://claude.ai) skill that turns a vague AI idea into an honest, one-page decision.

"We want to use AI for X" → a short first verdict, a few questions that could change it, and then a one-page scoping document with users, data, risks, success metrics, a small pilot and a clear verdict: **Go**, **Go, but smaller**, or **Not now**.

![Same question, different answer: Claude without and with the skill](docs/comparison.png)

## Why

Most AI projects fail before the first line of code. The problem was never defined, the data does not exist, nobody agreed on what "better" means, or a simple form would have done the job.

This skill is built to be honest rather than enthusiastic. It checks whether AI is needed at all, recommends simpler fixes first when they exist, and labels every estimate as an assumption, because a CEO will repeat the numbers in a scoping document.

## How it works

1. **Short first verdict:** 3–5 sentences with the likely verdict and the one insight that matters most.
2. **Up to 4 questions** that could still change the verdict, each with example answers.
3. **One-page scoping document:** problem today, users, data, "Do we need AI?", approach, success metrics, the 3 most relevant risks, a 2–4 week pilot with a stop criterion, open questions.
4. **Clear verdict.** The first verdict is provisional: if your answers point elsewhere, the skill changes it and says which answer changed it. If it recommends a smaller version of the idea, the original idea gets its own verdict too.

Legal blockers, like EU AI Act high-risk areas or health data, always appear in the risk table.

Say "just do it" to skip the questions. Bring several ideas at once, and you get a short comparison table and a recommendation which one to scope first. Mention that you are preparing a workshop, and you also get 5–7 questions to guide a team through the topic.

The skill answers in the language you write in.

## Examples

Real test runs (in German):

| Idea | Verdict |
| --- | --- |
| [Startup with 600 support tickets a week, CEO wants a chatbot](examples/01-support-chatbot.md) | Go, but smaller: reply drafts with human review first |
| [Same startup, same question, different answers: general questions, up-to-date help center](examples/05-support-chatbot-flipped.md) | First impression "Go, but smaller", changed to **Go** after the answers |
| [Daycare wants AI to write children's development reports automatically](examples/02-kita-reports.md) | Not now; as a drafting aid with staff review: Go, but smaller |
| [Online shop wants to find the most common complaints in 3,000 reviews a month](examples/03-review-analysis.md) | Go |
| [12-person trade business wants AI to forecast 3 years of revenue, with no digital numbers](examples/04-revenue-forecast.md) | Not now; digitise the numbers and plan with scenarios first: Go |
| [Agency with three AI ideas: social posts, screening job applications, drafting offers](examples/06-three-ideas.md) | Comparison table: offers Go, social posts Go but smaller, job applications Not now |

## Install

**Claude app (claude.ai):**

1. Download [`ai-use-case-scoping.zip`](ai-use-case-scoping.zip).
2. Go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and choose the ZIP file (do not unzip it).
3. Code execution must be turned on under **Settings → Capabilities**.
4. Start a new chat and describe your AI idea. To be sure the skill is used, add: "Use the ai-use-case-scoping skill."

See Anthropic's guide: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Claude Code:** copy the `ai-use-case-scoping` folder into your skills folder (`~/.claude/skills/`).

## What's inside

```
ai-use-case-scoping/
├── SKILL.md                     The instructions Claude follows
└── references/
    └── risk-checklist.md        Data, model, process and EU legal risks (GDPR, EU AI Act)
```

## Limits

- The scoping is only as good as the information you give it. Check the assumptions it marks.
- It gives orientation on GDPR and the EU AI Act, not legal advice. For sensitive cases, involve your data protection officer or legal team.
- The verdict supports a decision; people still make it.

## License

MIT, see [LICENSE](LICENSE). Free to use, change and share, including commercially, as long as the copyright notice stays.

## About

Built by [Irem Baykal](https://linkedin.com/in/irem-baykal), Berlin. I come from performance marketing and build AI tools you can actually check. More projects on [GitHub](https://github.com/IremLeyla).
