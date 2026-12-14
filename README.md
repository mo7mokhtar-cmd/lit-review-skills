# Literature review skills for Claude

Two Agent Skills for researchers who write systematic or scoping literature reviews with Claude.

| Skill | What it does |
|---|---|
| [`systematic-literature-review`](skills/systematic-literature-review/SKILL.md) | Plans, runs, audits and revises a systematic or scoping review: PRISMA 2020 and PRISMA-S, registration and a numbered deviation log, the search ledger, deduplication, a known-item recall test, dual screening with κ pilots, double extraction and calibration, one script for every count, claims tied to their denominators, an open deposit, and revision after an editor's review. It ends with a pre-submission checklist. |
| [`human-academic-prose`](skills/human-academic-prose/SKILL.md) | Drafts and revises academic text (sections, abstracts, cover letters, responses to reviewers) so it reads as a careful researcher wrote it, in the author's own voice. It ties claims to evidence and removes common AI-draft habits. It never changes a number, result or citation, and it does not replace AI-use disclosure. |

The review skill uses the prose skill for all its writing, so install both.

These skills grew out of a real PRISMA 2020 review that went through registration, dual screening, double extraction, an editorial audit and an open data deposit. Each rule is there because an editor or co-author once found the gap it closes.

## Install

**Claude apps (claude.ai, desktop).** Zip each folder under `skills/` on its own, so the zip holds `systematic-literature-review/SKILL.md`. Then upload it in Settings, under Capabilities, Skills. Do the same for `human-academic-prose`.

**Claude Code.** Copy the folders into your personal skills folder:

```bash
git clone <this repository's URL>
cp -r <repository folder>/skills/* ~/.claude/skills/
```

Or copy them into a project's `.claude/skills/` folder to use them in that project only.

## Use

You don't need to call the skills by name. Claude loads them when a request fits, for example:

- "Plan a scoping review of bike-share equity studies and draft the OSF registration."
- "Check my methods section against PRISMA 2020 and list what's missing."
- "The editor says our counts don't match between the abstract and the flow diagram. Help me fix it."
- "Revise this discussion section so it reads less like an AI draft."

## Limits

The skills guide the work. They don't replace the reporting guideline, the journal's instructions or your co-authors' judgement. No check can certify text as human-written, and AI-use disclosure rules still apply.
