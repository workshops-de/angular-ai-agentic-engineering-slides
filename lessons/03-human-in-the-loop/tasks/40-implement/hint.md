- **Create a branch** Uncommitted files come along when you switch to the new branch.

```bash
git switch -c reading-board
git add -A
git commit -m "docs: spec and tickets for the reading board"
```

---

- **Know your starting point** This command runs lint, tests and build for all projects of the workspace.

```bash
npx nx run-many -t lint test build
```

---

- **Implement one ticket** Pass the path of the ticket file, so that there is no doubt which ticket you mean. The agent should name the title of the ticket before it starts. In Claude Code, `/clear{:bash}` gives you a new session.

```bash
/implement .scratch/<feature>/issues/01-<slug>.md
```

---

- **Check the result** The review at the end compares the changes with a starting point. If the agent asks for it, give it the commit you started from.

```bash
# run before the ticket and keep the hash
git rev-parse --short HEAD

# run after the ticket
git log --oneline main..HEAD
npx nx run-many -t lint test build
```

The review has two parts: _Standards_ and _Spec_. Treat each finding as a claim that you verify. In Claude Code, the installed `code-review{:bash}` skill takes the place of the built-in command with the same name. If the review keeps starting more and more agents, stop it.

---

- **Close the ticket** Change `- [ ]{:markdown}` to `- [x]{:markdown}` for every met criterion. Add a short note at the end of the file.

```markdown
## Comments

Implemented and checked in the app.
```

```bash
git add -A
git commit -m "docs: close ticket 01"
```

---

- **Next ticket** Check the line _Blocked by_ of the next ticket first.

---

- **Evaluate** Did you have to explain something again that you had already settled in the grilling? Check whether it is in the spec or in the ticket. This command shows what the one-shot changed:

```bash
git diff main...one-shot --stat
```
