- **Start from a clean state** Run the commands on a clean working tree. API and app each need their own terminal.

```bash
git switch main
git switch -c one-shot
```

```bash
# first terminal, the API runs on http://localhost:4730
npx bookmonkey-api
```

```bash
# second terminal, the app runs on http://localhost:4200
npm start
```

To switch off a skill, use the skill settings of your tool. Alternatively add `disable-model-invocation: true{:yaml}` to the frontmatter of its `SKILL.md`. Claude Code, VS Code and OpenCode then no longer pick it up on their own. For other tools, check their documentation. Remember to look at your personal skills too, not only at those in the project.

---

- **Send the requirement** Start a new chat or session so that nothing from earlier work is in the context. Do not switch on a planning mode.

---

- **Try the app** Open http://localhost:4200. If the app does not start, hand the error message to the agent. Do not add new requirements.

---

- **Note the silent decisions** Go through the app and ask for every behaviour: did I ask for this? Then read the changed files and ask the same.

```bash
git status
git diff
```

---

- **Keep the branch** Use `git add -A{:bash}` so that new files are included.

```bash
git add -A
git commit -m "feat: reading board as one-shot"
git switch main
```
