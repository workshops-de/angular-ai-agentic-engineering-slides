- **Write the spec** The skill does not interview you again, it summarises what you discussed. A seam is the public boundary where a test observes the behaviour. Ask the agent which behaviour a proposed seam catches and which it misses.

---

- **Read and correct the spec** The spec is stored in `.scratch/<feature>/spec.md`, the agent chooses the feature name. Read the testing decisions and the section _Out of Scope_ especially carefully. Tell the agent what to change, or edit the file yourself.

---

- **Cut the tickets** Call the skill without further text, the conversation is its input.

---

- **Check the cut and approve** You can answer for example: "Merge 2 and 3" or "Ticket 1 only delivers a data layer, cut it so that I can see something in the browser". After your approval there is one file per ticket:

```bash
.scratch/<feature>/
├── spec.md
└── issues/
    ├── 01-<slug>.md
    └── 02-<slug>.md
```

Open the files. Each one describes what to build, what blocks it, its status `ready-for-agent{:bash}` and its acceptance criteria. Do not start the implementation yet.

---

- **Mark open questions** Tell the agent: "If something in a ticket is unclear, write the open question into the ticket and set the status `needs-triage`." Such tickets are not built yet. With `/triage{:bash}` you can work through the open questions later, answer them and document the answer in the ticket. Only then does the ticket become `ready-for-agent{:bash}`.

---

- **Observe the context** Many tools show the context usage in the chat window. In Claude Code you can run `/context{:bash}`.
