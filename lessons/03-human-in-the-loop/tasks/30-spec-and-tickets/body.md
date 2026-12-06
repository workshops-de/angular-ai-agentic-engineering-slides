Turn the shared understanding into written work orders. Stay in the **same session** as in the grilling, do not clear or compact it.

- **Write the spec** Call `/to-spec{:bash}`. Before writing, the agent proposes where the feature gets tested (the seams). Check this proposal and answer it.

---

- **Read and correct the spec** Compare it with your answers from the grilling. Is something missing, softened or invented? What is out of scope? Correct the spec until you would sign it.

---

- **Cut the tickets** Call `/to-tickets{:bash}` in the same session. The agent proposes a breakdown and asks you about it.

---

- **Check the cut and approve** Ask for every ticket: what can I show when it is done? Is each ticket a vertical slice, or is it only one layer? Does the order make sense? Merge or split until it fits, and only then approve.

---

- **Mark open questions** If a ticket still has open questions, the agent must not set it to `ready-for-agent{:bash}`. It sets the label `needs-triage{:bash}` instead.

---

- **Observe the context** How full is the context window of this session now? What of it would a new session know, and from where?
