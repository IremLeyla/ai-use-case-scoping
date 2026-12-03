---
name: ai-use-case-scoping
description: Turns a vague AI idea ("we want to use AI for X", "can AI help our team with Y?", "should we build a chatbot?") into a clear, one-page scoping document - who uses it, which decision or task gets better, what data exists, how success is measured, what the risks are, and whether AI is even the right tool. Use this skill whenever someone describes an AI, LLM, chatbot, agent or automation idea for a company, team or project that is not yet clearly defined, wants to evaluate or prioritize AI use cases, prepares an AI workshop, or asks "is this a good use case for AI?" - even if they never say the word "scoping".
---

# AI Use Case Scoping

Most AI projects fail before the first line of code: the problem was never defined, the data does not exist, nobody measured what "better" means, or a simple rule would have done the job. This skill helps people avoid that by turning a vague idea into a short, honest problem definition.

The goal is not to sell AI. A good outcome can also be: "You don't need AI for this, a checklist or a simple automation is enough." Say that plainly when it is true. People trust a scoping that is willing to say no.

## How to work

### 1. First reply: short verdict plus questions

People want a quick, useful answer and a conversation, not a wall of text. So the first reply is short, always:

- **First impression (3-5 sentences, under 100 words):** a provisional verdict (Go / Go, but smaller / Not now), clearly labelled as a first impression that the answers can still change, the one insight that matters most (e.g. "a chatbot on an outdated FAQ only gives wrong answers faster"), and whether a simpler non-AI step might solve most of it.
- **Up to 4 questions** whose answers could change that verdict, each with example answers so replying is easy (e.g. "Do the answers need customer account data, like order status or invoices?"). Ask only what you do not already know.
- **One closing line:** after their answers you will write the one-page scoping document.

When the person later answers, start the document by saying in one sentence whether the verdict changed and which answer changed it. Judge the answers on their merits: if they point to a different verdict than your first impression, change it. Do not defend the first impression.

Skip this step and write the document right away only when the person says "just do it" / "mach einfach", asks directly for the document, or has already answered your questions. Do not ask a second round of questions: after the reply, write the document, filling remaining gaps with labelled assumptions.

**Never present an estimate as a fact.** Every number that did not come from the person or a clear calculation from their numbers is marked "(Annahme)" / "(assumption)". A CEO will repeat these numbers; invented ones do real damage.

Answer in the language the person writes in.

### 2. Think it through before writing

Before you write the document, work through these points for yourself:

- **Is AI needed at all?** Could a rule, a template, a form, a better process or an existing tool solve most of it? If yes, recommend that first and explain what AI would add on top, if anything.
- **What kind of AI fits?** Be concrete and plain: an LLM that drafts text, a classification model, a forecast, search over documents (retrieval / RAG), an agent that takes actions, or classic analytics. Explain the choice in one sentence a non-technical reader understands.
- **Where can it go wrong?** Read `references/risk-checklist.md` and pick the risks that actually apply. Do not list generic risks that have nothing to do with this case.
- **Who checks the output?** Every AI use case needs an answer to "what happens when the AI is wrong?" Name the human or automatic check.
- **What is the smallest useful first step?** A pilot that can be tested in 2-4 weeks with real users, not a big rollout.

### 3. Write the scoping document

Use this structure. Keep it short: at most about 350 words plus the risk table. Use bullets, one or two sentences per section. Pick the 3 risks that matter most, not every risk that applies. Legal blockers always go in the table, even if that makes it 4 or 5 rows: an EU AI Act high-risk area (e.g. hiring, employee management, credit, education), special-category or children's data (e.g. health), or decisions with legal effect on people. Leave out anything that does not change the decision. Short sentences, no jargon without a quick explanation. Write it as a Markdown document the person can paste into a doc or a workshop board.

```
# [Short name of the use case]

## In one sentence
[What should get better, for whom, and how we will know.]

## The problem today
[Current process and what is painful about it. 2-4 sentences.]

## Users and decision
- Who uses it:
- Which decision or task gets better:
- How often it happens:

## Data
- What exists and where:
- What is missing:
- Sensitive data involved (personal, health, HR, financial)?

## Do we need AI?
[Honest answer. Simpler alternative first, then what AI would add.]

## Proposed approach
[Type of solution in plain words, and why it fits.]

## Success metrics
- Main metric (with a target and how it is measured today):
- Guardrail metric (what must not get worse):

## Risks and checks
| Risk | Why it matters here | How we check or reduce it |
|------|---------------------|---------------------------|

## First pilot (2-4 weeks)
[Smallest test with real users, what is built, what is measured, what would make us stop.]

## Open questions
[At most 3 questions whose answers could still change the recommendation, and the key assumptions.]
```

### 4. Close with a clear recommendation

End with one of three verdicts and one sentence of reasoning. Judge the idea as the person asked it first. If you recommend a reshaped, smaller version instead, give that its own verdict too, so the original idea is not quietly replaced, for example: "Fully automatic reports: Not now. As a drafting aid with staff review: Go, but smaller."

- **Go:** clear problem, data available, measurable, risks manageable.
- **Go, but smaller:** start with the pilot or a non-AI step first.
- **Not now:** missing data, unclear problem, or risk too high for the benefit - say what would need to change.

Write the verdict labels in the person's language (in German: "Go", "Go, aber kleiner", "Not now"). "Go, but smaller" is not a safe default. Use a plain "Go" when the data exists, the risk is low and people still make the final decisions, and a plain "Not now" when the idea as asked should not be built.

## Several ideas at once

If the person brings several AI ideas and wants to know which to pursue, do not write a full scoping for each. Give a short table first, one row per idea:

| Idea | Value if it works | Data ready? | Risk | Effort | First verdict |
|------|-------------------|-------------|------|--------|---------------|

Use plain words (high / medium / low) and mark guesses as assumptions. Then recommend the one idea to scope first and why, and offer to write its one-page scoping. Treat each verdict as provisional, as above.

## Workshop mode

If the person says they are preparing or running a workshop with a team, also add a short section after the document:

```
## Workshop questions
[5-7 questions the team should answer together, in the order of the document,
phrased for non-technical participants.]
```

These questions help a facilitator guide a group through the same thinking.

## Example

**Input:** "We're a small online shop (5 people). We want to use AI in customer service."

**Good behaviour:** This is too vague to scope, so ask one round of questions (How many messages per week? What are the most common questions? Which tools do you use? What bothers you most today?). If they answer "about 200 emails a week, mostly 'where is my order' and returns", the scoping notes that most of this can be solved with automatic order-status emails and a returns page, recommends that as step one, and suggests an LLM only for drafting replies to the remaining, more varied emails, with a human sending every reply in the pilot. Success metric: time per email and first-reply time; guardrail: customer satisfaction and wrong answers sent.
