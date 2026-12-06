- **Define the trigger** A good `description{:bash}` names the task and the occasion: _Creates ... Use when the user asks for ..._

---

- **Write the skill** The folder name must match `name{:bash}`. Use lowercase letters, numbers and hyphens. Put the folder where your tool looks for skills, for example `.claude/skills/`, `.agents/skills/`, `.opencode/skills/`, `.github/skills/` or `.cursor/skills/`. Check the documentation of your tool.

```md
<!-- my-skill/SKILL.md -->
---
name: my-skill
description: <What it does>. Use when <occasion>.
---

# <Title>

<Your own, concrete instructions>
```

---

- **Compare** Remove or rename the skill folder for the run without the skill.

---

- **Test the trigger** Send the prompts **without** calling the skill explicitly and watch whether it is loaded. Example for a code review skill: _Review my changes in the loan service_ should activate it, _Fix the typo in the header_ must not.
