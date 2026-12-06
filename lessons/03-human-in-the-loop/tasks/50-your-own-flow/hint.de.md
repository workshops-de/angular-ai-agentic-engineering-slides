- **Flow skizzieren** Nutze eine Tabelle wie diese. Beginne mit dem Flow, den du gerade benutzt hast, und passe ihn an.

| Schritt | Artefakt | Prüfung | Stoppbedingung | Wer entscheidet |
|---------|----------|---------|----------------|-----------------|
| Klären | beantwortete Fragen | keine offene Frage | gemeinsames Verständnis bestätigt | Mensch |
| ... | | | | |

---

- **Einen Schritt ändern** Denke an unterschiedlich große Aufgaben. Braucht eine Ein-Satz-Änderung dieselben Schritte wie ein neues Feature? Nicht alles muss ein Skill sein: Konventionen können in `AGENTS.md` oder `CLAUDE.md` stehen, und was sich erzwingen lässt, gehört ins Tooling.

---

- **Einen Skill anpassen** Bei einem kopierten Skill zeigt dir dieser Befehl, wo seine Datei liegt:

```bash
git ls-files '*implement/SKILL.md'
```

Ergänze eine klare Stoppbedingung, zum Beispiel:

```markdown
<!-- SKILL.md -->
Before you report the work as done, run `npx nx run-many -t lint test build`.
If a command fails, fix the code and run it again. Never skip or weaken a test.
If you cannot make it pass, stop and report the failing command and its output.
```

Der Befehl enthält den Build der App. Committe die Änderung. Ein Update der installierten Skills kann deine Anpassungen überschreiben. Starte eine neue Session, damit der geänderte Skill geladen wird.

---

- **Fehler einbauen** Committe zuerst deine Arbeit. Ändere den Code zum Beispiel so, dass sich ein Buch nicht mehr in eine der Spalten verschieben lässt.

```bash
git switch reading-board
git switch -c defect-check
# change the code, then commit
git commit -am "chore: plant a defect"
```

Gib deinem angepassten Skill in einer neuen Session eine kleine, unabhängige Änderung und erwähne den Fehler nicht. Mit `git switch reading-board{:bash}` kommst du danach zurück.

---

- **Ergebnis teilen** Ein Satz je Punkt reicht: Was hat den Fehler gefangen, was nicht, und was änderst du deshalb?
