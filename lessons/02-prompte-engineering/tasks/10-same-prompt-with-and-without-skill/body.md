Build the same feature twice: once without and once with the `angular-developer{:bash}` skill of the Angular team. Then compare both results.

- **Prepare two branches** Create `without-skill{:bash}` and `with-skill{:bash}` from the same starting point.

---

- **Run without the skill** On `without-skill{:bash}`, start a **new session** and send exactly this prompt. Commit the result.

> Build a form to create a book. The publisher is picked via an autocomplete, publishers come from the server. Show validation errors.

---

- **Run with the skill** On `with-skill{:bash}`, install the skill, start a **new session**, call the skill explicitly and send the same prompt. Commit the result.

---

- **Compare with the scorecard** Check both branches and try the form in the browser.

| Check | Without | With |
|-------|---------|------|
| `ng build{:bash}` passes | | |
| The form uses Signal Forms | | |
| No `null{:ts}` in the form model | | |
| No `[disabled]{:html}`, `min{:html}` or `max{:html}` next to `[formField]{:html}` | | |
| Publishers are read with `httpResource{:ts}` | | |
| `value(){:ts}` is guarded with `hasValue(){:ts}` | | |
| The autocomplete uses `ngCombobox{:html}` | | |
| The autocomplete works with the keyboard only | | |

> **Note:** Results differ between tools and models. Compare your own two runs, not your result with your neighbour's.
