- **Define the trigger** A good `description{:bash}` names the task and the occasion: _Creates ... Use when the user asks for ..._

---

- **Write the skill** The folder name must match `name{:bash}`. Use lowercase letters, numbers and hyphens. Put the folder where your tool looks for skills, for example `.claude/skills/`, `.agents/skills/`, `.opencode/skills/`, `.github/skills/` or `.cursor/skills/`. Check the documentation of your tool.

```md
<!-- nx-library/SKILL.md -->
---
name: nx-library
description: Creates an Nx library following our architecture rules. Use when the user asks for a new library or feature module.
---

# Nx library

## Steps

1. Ask for the domain and the library type if they are missing.
2. Generate the library with the Nx generator. Never create the folders by hand.
3. Read references/boundaries.md and check the imports.
4. Run lint and fix all violations before you finish.
```

---

- **Compare** Remove or rename the skill folder for the run without the skill.

---

- **Test the trigger** Send the prompts **without** calling the skill explicitly and watch whether it is loaded. Example for an Nx library skill: _Create a library for loans_ should activate it, _Fix the typo in the header_ must not.
