Use the `angular-testing{:bash}` skill from Marmicode to create a component test in Vitest Browser Mode. You do not write the test yourself. Work on your branch `with-skill{:bash}` with the book form from the first task.

- **Check before you install** List the skills of `marmicode/skills` and read the `SKILL.md` of `angular-testing{:bash}`. Who wrote it, what does it tell the agent to do, does it contain scripts?

---

- **Install the skill** Add only `angular-testing{:bash}` to your project and start a **new session**.

---

- **Let the agent write the test** Call the skill explicitly and hand over this test case. If your labels or messages differ, use yours.

> Test the create book form in Vitest Browser Mode.
> Given the publishers Manning, O'Reilly and Packt.
> When I type "man" into the field Publisher and choose the suggestion with the keyboard only,
> then the field Publisher contains "Manning".
> When I leave the field Title empty and move on, then I see "Title is required".

---

- **Watch it run** Run the test with a visible browser and watch what happens.

---

- **Review the result** Does the test use the form the way a user does? How does it replace the server? Did you see it fail for the right reason?

> **Note:** A failing test can be a real finding. Fix the form, not the expectation.
