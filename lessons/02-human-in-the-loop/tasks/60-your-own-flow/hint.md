- **Sketch your flow** Use a table like this. Start with the flow you just used and adjust it.

| Step | Artifact | Check | Stop condition | Who decides |
|------|----------|-------|----------------|-------------|
| Clarify | answered questions | no open question | shared understanding confirmed | human |
| ... | | | | |

---

- **Change one step** Think about different sizes of work. Does a one-sentence change need the same steps as a new feature? Not everything has to be a skill: conventions can go into `AGENTS.md` or `CLAUDE.md`, and what can be enforced belongs into the tooling.

---

- **Adapt a skill** For a copied skill, this command shows you where its file is:

```bash
git ls-files '*implement/SKILL.md'
```

Add a clear stop condition, for example:

```markdown
<!-- SKILL.md -->
Before you report the work as done, run `npx nx run-many -t lint test build`.
If a command fails, fix the code and run it again. Never skip or weaken a test.
If you cannot make it pass, stop and report the failing command and its output.
```

The command includes the build of the app. Commit the change. An update of the installed skills can overwrite your edits. Start a new session so that the changed skill is loaded.

---

- **Plant a defect** Commit your work first. For example, change the code so that a book can no longer be moved into one of the columns.

```bash
git switch reading-board
git switch -c defect-check
# change the code, then commit
git commit -am "chore: plant a defect"
```

In a new session, give your adapted skill a small, unrelated change and do not mention the defect. Afterwards go back with `git switch reading-board{:bash}`.

---

- **Share your result** One sentence per point is enough: what caught the defect, what did not, and what you change because of it.
