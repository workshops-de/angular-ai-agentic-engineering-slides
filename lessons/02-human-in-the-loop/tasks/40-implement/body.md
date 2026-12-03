Build your tickets one by one. The goal is one or two finished and checked tickets, **not** the whole board.

- **Create a branch** `/implement{:bash}` commits to the current branch. Create the branch `reading-board{:bash}` from `main{:bash}` and commit the spec, the tickets and the documents from the grilling there.

---

- **Know your starting point** Run the project checks once before the agent changes anything. Note what already fails.

---

- **Implement one ticket** Start a **new session** and call `/implement{:bash}` with the first ticket that is not blocked. Agree on the seams if the agent asks, and watch whether a test fails before it passes.

---

- **Check the result** Do not rely on "done". Run the checks yourself, read the review findings and decide which of them are right, and try the app against the acceptance criteria of the ticket.

---

- **Close the ticket** The skill does not close it for you. Tick the criteria that are really met, note the state in the ticket file and commit.

---

- **Next ticket** Start a **new session** again and continue with the next ticket.

---

- **Evaluate** What did the new session know from the ticket without your conversation, and what was missing? Compare the result and your way to it with the branch `one-shot{:bash}`.
