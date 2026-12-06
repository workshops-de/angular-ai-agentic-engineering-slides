- **Check before you install** Use the first command. The files are on GitHub in `marmicode/skills`, folder `skills/angular-testing`.

```bash
npx skills add marmicode/skills --list
npx skills add marmicode/skills --skill angular-testing
```

---

- **Install the skill** Use the second command and select your tool. The installation is recorded in _skills-lock.json_.

---

- **Let the agent write the test** Start your prompt with `/angular-testing{:bash}` (Claude Code, VS Code) or `@angular-testing{:bash}` (OpenCode), followed by the test case.

---

- **Watch it run** `chromium{:bash}` opens a browser window, `chromiumHeadless{:bash}` does not.

```bash
# Angular CLI
ng test --browsers=chromium

# Nx workspace
npx nx test <project-name> --browsers=chromium
```

---

- **Review the result** Look for queries by role and label such as `page.getByLabelText('Publisher'){:ts}`. To see the test fail, break the behaviour on purpose, run it, and revert the change.
