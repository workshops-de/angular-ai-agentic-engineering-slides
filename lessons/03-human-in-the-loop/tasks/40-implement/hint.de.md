- **Branch anlegen** Nicht committete Dateien kommen beim Wechsel auf den neuen Branch mit.

```bash
git switch -c reading-board
git add -A
git commit -m "docs: spec and tickets for the reading board"
```

---

- **Ausgangslage kennen** Dieser Befehl führt Lint, Tests und Build für alle Projekte des Workspace aus.

```bash
npx nx run-many -t lint test build
```

---

- **Ein Ticket implementieren** Übergib den Pfad der Ticketdatei, damit klar ist, welches Ticket du meinst. Der Agent sollte den Titel des Tickets nennen, bevor er loslegt. In Claude Code bekommst du mit `/clear{:bash}` eine neue Session.

```bash
/implement .scratch/<feature>/issues/01-<slug>.md
```

---

- **Ergebnis prüfen** Das Review am Ende vergleicht die Änderungen mit einem Ausgangspunkt. Fragt der Agent danach, nenne ihm den Commit, von dem du gestartet bist.

```bash
# run before the ticket and keep the hash
git rev-parse --short HEAD

# run after the ticket
git log --oneline main..HEAD
npx nx run-many -t lint test build
```

Das Review hat zwei Teile: _Standards_ und _Spec_. Behandle jeden Befund als Behauptung, die du nachprüfst. In Claude Code tritt der installierte Skill `code-review{:bash}` an die Stelle des eingebauten Befehls mit demselben Namen. Startet das Review immer mehr Agenten, brich es ab.

---

- **Ticket abschließen** Ändere `- [ ]{:markdown}` in `- [x]{:markdown}` für jedes erfüllte Kriterium. Ergänze am Ende der Datei eine kurze Notiz.

```markdown
## Comments

Implemented and checked in the app.
```

```bash
git add -A
git commit -m "docs: close ticket 01"
```

---

- **Nächstes Ticket** Prüfe zuerst die Zeile _Blocked by_ des nächsten Tickets.

---

- **Auswerten** Musstest du etwas erneut erklären, das ihr im Grilling schon geklärt hattet? Prüfe, ob es in der Spec oder im Ticket steht. Dieser Befehl zeigt, was der One-Shot geändert hat:

```bash
git diff main...one-shot --stat
```
