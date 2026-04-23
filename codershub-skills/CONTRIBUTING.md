# How to Write a New Skill for CodersHub

This guide is for anyone adding or updating skills in the `skills/` directory.

---

## When to Create a New Skill

Create a new skill when:
- A recurring workflow isn't covered by existing skills
- A new arm, integration, or tool is added to CodersHub
- A team member keeps explaining the same thing to Claude repeatedly
- An existing skill is getting too long (>300 lines → split it)

---

## Skill File Template

```markdown
---
name: codershub-<category>-<name>
description: >
  [2–4 sentences. Must include:]
  [1. What this skill enables Claude to do]
  [2. Specific use cases]
  [3. Trigger phrases — the exact words someone would say to need this skill]
  [Be specific. Vague descriptions = skill never gets used.]
---

# [Skill Title] — CodersHub Innovations

[1–2 sentence intro. What is this, why does it matter?]

---

## [Section 1 — the most important thing]
[Content]

## [Section 2]
[Content]

## [Add as many sections as needed, but keep total under 300 lines]
```

---

## Description Writing Rules

The `description` field is the most important part — it determines when Claude
uses this skill. Follow these rules:

✅ **Include trigger phrases** — the exact words someone would type
✅ **Be specific** — "DevCore cohort enrollment" not "bootcamp stuff"
✅ **List use cases** — "Use when X, Y, or Z"
✅ **Mention the arm** if arm-specific

❌ Don't write vague descriptions like "general coding help"
❌ Don't make it too short — be thorough in the description

---

## Content Rules

- Keep skills under **300 lines** for SKILL.md, under **150 lines** for sub-skills
- Use **tables** for structured reference data (much easier to scan)
- Use **code blocks** for all code examples
- Include **templates** for recurring documents/messages/forms
- Always mention the **arm** when arm-specific content
- Always include **Africa-first context** where relevant

---

## After Writing

1. Add it to `INDEX.md` with a one-line description
2. Add it to `CLAUDE.md` routing table
3. Test it: open Claude, upload `SKILL.md` + your new skill, ask a relevant question
4. If the response is better than without the skill → ship it
5. Announce in `#engineering` Slack: "New skill added: [name] — covers [what]"

---

## Updating an Existing Skill

- Change the content, keep the same `name` in frontmatter
- Update the `description` if triggers have changed
- Add a comment at the top: `<!-- Updated: YYYY-MM-DD — what changed -->`
- Notify the team (whoever uses that skill most frequently)

---

*Skills are company IP. Handle with the same care as production code.*
