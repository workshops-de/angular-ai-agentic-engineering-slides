- **Let your partner test** Make sure that the API and the app are running.

```bash
git switch reading-board
npx bookmonkey-api   # first terminal
npm start            # second terminal
```

Only part of the board may be built. Tell your partner what your finished tickets cover.

---

- **Receive a report** Create a new file in `.scratch/<feature>/issues/` with the next free number, for example `07-<short-title>.md`.

```markdown
# 07: <short title>

**Status:** needs-triage

What I did:
What I expected:
What happened instead:
```

For a wish, describe what you would like to do and why.

---

- **Run the triage** Pass the path of the file.

```bash
/triage .scratch/<feature>/issues/07-<short-title>.md
```

---

- **Decide** The agent recommends a category (`bug{:bash}` or `enhancement{:bash}`) and a state, then it waits for you. For a bug it tries to reproduce it. It may also grill you about open questions. The states are:

| State | Meaning |
|-------|---------|
| `needs-triage{:bash}` | Still has to be evaluated |
| `needs-info{:bash}` | Waiting for the reporter |
| `ready-for-agent{:bash}` | Clear enough for an agent |
| `ready-for-human{:bash}` | A human has to implement it |
| `wontfix{:bash}` | Will not be done |

---

- **Check the outcome** Open the file again. Look at the line _Status_ and at the section _Comments_. For `ready-for-agent{:bash}` you find a brief for the agent there. A rejected wish is also recorded in the folder `.out-of-scope/`.

---

- **Swap roles** Start again with the first step.
