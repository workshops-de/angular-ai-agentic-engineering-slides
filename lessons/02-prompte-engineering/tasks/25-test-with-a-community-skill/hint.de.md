- **Vor dem Installieren prüfen** Nutze den ersten Befehl. Die Dateien liegen auf GitHub in `marmicode/skills` im Ordner `skills/angular-testing`.

```bash
npx skills add marmicode/skills --list
npx skills add marmicode/skills --skill angular-testing
```

---

- **Skill installieren** Nutze den zweiten Befehl und wähle dein Tool aus. Die Installation wird in _skills-lock.json_ festgehalten.

---

- **Den Agenten den Test schreiben lassen** Beginne deinen Prompt mit `/angular-testing{:bash}` (Claude Code, VS Code) oder `@angular-testing{:bash}` (OpenCode), danach folgt der Testfall.

---

- **Beim Ausführen zusehen** `chromium{:bash}` öffnet ein Browserfenster, `chromiumHeadless{:bash}` nicht.

```bash
# Angular CLI
ng test --browsers=chromium

# Nx workspace
npx nx test <project-name> --browsers=chromium
```

---

- **Ergebnis prüfen** Achte auf Abfragen über Rolle und Label wie `page.getByLabelText('Publisher'){:ts}`. Um den Test scheitern zu sehen, baue absichtlich einen Fehler ein, führe ihn aus und nimm die Änderung zurück.
