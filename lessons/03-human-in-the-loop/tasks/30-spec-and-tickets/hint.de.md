- **Spec schreiben** Der Skill befragt dich nicht erneut, er fasst zusammen, was ihr besprochen habt. Ein Seam ist die öffentliche Grenze, an der ein Test das Verhalten beobachtet. Frag den Agenten, welches Verhalten ein vorgeschlagener Seam abfängt und welches nicht.

---

- **Spec lesen und korrigieren** Die Spec liegt in `.scratch/<feature>/spec.md`, den Feature-Namen wählt der Agent. Lies die Testentscheidungen und den Abschnitt _Out of Scope_ besonders genau. Sag dem Agenten, was er ändern soll, oder bearbeite die Datei selbst.

---

- **Tickets schneiden** Rufe den Skill ohne weiteren Text auf, die Unterhaltung ist seine Eingabe.

---

- **Schnitt prüfen und freigeben** Du kannst zum Beispiel antworten: "Merge 2 and 3" oder "Ticket 1 only delivers a data layer, cut it so that I can see something in the browser". Nach deiner Freigabe gibt es eine Datei je Ticket:

```bash
.scratch/<feature>/
├── spec.md
└── issues/
    ├── 01-<slug>.md
    └── 02-<slug>.md
```

Öffne die Dateien. Jede beschreibt, was gebaut wird, was sie blockiert, den Status `ready-for-agent{:bash}` und die Akzeptanzkriterien. Starte die Implementierung noch nicht.

---

- **Offene Fragen markieren** Sag dem Agenten: "Wenn in einem Ticket etwas unklar ist, schreibe die offene Frage ins Ticket und setze den Status `needs-triage`." Solche Tickets werden noch nicht gebaut. Mit `/triage{:bash}` kannst du die offenen Fragen später abarbeiten, beantworten und die Antwort im Ticket dokumentieren. Erst danach wird das Ticket `ready-for-agent{:bash}`.

---

- **Kontext beobachten** Viele Tools zeigen die Kontextnutzung im Chatfenster an. In Claude Code kannst du `/context{:bash}` ausführen.
