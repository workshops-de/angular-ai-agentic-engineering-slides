- **Install the skills** Replace the agent name with yours: `claude-code{:bash}`, `cursor{:bash}`, `github-copilot{:bash}` (also for VS Code) or `opencode{:bash}`. When the installer asks for the installation scope, choose **Project**. If it asks for the installation method, choose the copy option.

```bash
git switch main
npx skills@latest add mattpocock/skills -a claude-code \
  -s setup-matt-pocock-skills grill-with-docs grilling domain-modeling \
     to-spec to-tickets implement tdd codebase-design code-review triage
```

The list contains more skills than you call yourself: `/grill-with-docs{:bash}` needs `grilling{:bash}` and `domain-modeling{:bash}`, `/implement{:bash}` needs `tdd{:bash}` and `code-review{:bash}`.

---

- **Set up the project once** Call the skill at the start of your message: `/setup-matt-pocock-skills{:bash}` in Claude Code and VS Code, `@setup-matt-pocock-skills{:bash}` in OpenCode. For other tools, check their documentation. This applies to all skills in the following tasks. Answer like this:

| Question | Answer |
|----------|--------|
| Issue tracker | Local Markdown (the skill may propose GitHub, because your repository is hosted there) |
| Triage labels | Keep the default labels |
| Domain docs | Single context, if it asks at all |
| Which file to create, if it asks | `CLAUDE.md` for Claude Code, otherwise `AGENTS.md` |

Check the draft, let the agent write it and commit.

```bash
git add -A
git commit -m "chore: set up agent skills"
```

---

- **Start the grilling** Put the skill call first and the requirement after it, in the same message. Check that the agent loads `grilling{:bash}` and `domain-modeling{:bash}`. If all questions arrive at once and without recommendations, ask the agent which skills it loaded.

---

- **Answer the questions** The questions come in rounds and are numbered, so you can answer like "1 yes, 2 no, because ...". If you do not understand a question, ask back. If you run short of time, say which topics you leave out of scope. You may see a `GLOSSARY.md` and files in `docs/adr/` appear, that is intended.

---

- **Compare with your notes** Put both lists side by side and mark what appears on only one of them.
