# Write Naturally

`write-naturally` is a Codex skill for drafting and revising prose so it sounds clear, specific, and appropriate to its author and audience.

## Where it came from

This skill was created from Wikipedia's community-written field guide, [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

The Wikipedia page describes patterns editors often notice in AI-generated text, including:

- Unsupported claims about importance, impact, or wider trends
- Promotional language and vague attribution
- Superficial analysis added after factual statements
- Repetitive sentence structures and forced three-item lists
- Generic introductions, summaries, and conclusions
- Excessive headings, bold text, and other formatting

Codex read the article and turned its observations into a reusable writing workflow. The resulting skill does not try to fool AI detectors or deliberately add mistakes. Instead, it encourages writing based on concrete facts, an appropriate voice, natural sentence rhythm, and defensible editorial choices.

## What the skill does

The skill guides Codex through four stages:

1. Establish the intended author, audience, purpose, and tone.
2. Draft from concrete facts, examples, decisions, and consequences.
3. Remove generic or overly patterned writing habits.
4. Review the result for specificity, accuracy, and natural rhythm.

When revising existing text, it also instructs Codex to preserve the original meaning and avoid inventing supporting facts.

## Using the skill

Clone the repository directly into your Codex skills directory:

```powershell
git clone https://github.com/taupirho/write-naturally.git "$HOME\.codex\skills\write-naturally"
```

Then mention `$write-naturally` in a prompt:

```text
Use $write-naturally to rewrite this email so it sounds direct and friendly:
[paste email]
```

```text
Use $write-naturally to revise this article while preserving its meaning and factual boundaries:
[paste article]
```

Codex may also activate the skill automatically when asked to make prose sound more natural, less robotic, or less like generic AI-generated writing.

## Create the skill from scratch
Alternatively, if you're on another coding agent e,g Cursor, Claude etc .., you can create your own skill file.
Here is the prompt I used to create write-naturally.

```
read this wikipedia post on signs of ai writing and produce a skill that can be used to
write more naturally, the way a human would

https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
```

## Skill files

- [`SKILL.md`](SKILL.md): Instructions and triggering description
- [`agents/openai.yaml`](agents/openai.yaml): Codex interface metadata
