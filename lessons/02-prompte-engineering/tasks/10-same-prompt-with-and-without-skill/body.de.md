Baue dasselbe Feature zweimal: einmal ohne und einmal mit dem Skill `angular-developer{:bash}` des Angular-Teams. Vergleiche danach beide Ergebnisse.

- **Zwei Branches vorbereiten** Lege `without-skill{:bash}` und `with-skill{:bash}` vom selben Startstand an.

---

- **Lauf ohne Skill** Starte auf `without-skill{:bash}` eine **neue Session** und sende genau diesen Prompt. Committe das Ergebnis.

> Build a form to create a book. The publisher is picked via an autocomplete, publishers come from the server. Show validation errors.

---

- **Lauf mit Skill** Installiere auf `with-skill{:bash}` den Skill, starte eine **neue Session**, rufe den Skill explizit auf und sende denselben Prompt. Committe das Ergebnis.

---

- **Mit der Scorecard vergleichen** Prüfe beide Branches und probiere das Formular im Browser aus.

| Prüfung | Ohne | Mit |
|---------|------|-----|
| `ng build{:bash}` läuft ohne Fehler | | |
| Das Formular nutzt Signal Forms | | |
| Kein `null{:ts}` im Formularmodell | | |
| Kein `[disabled]{:html}`, `min{:html}` oder `max{:html}` neben `[formField]{:html}` | | |
| Verlage werden mit `httpResource{:ts}` gelesen | | |
| `value(){:ts}` ist mit `hasValue(){:ts}` abgesichert | | |
| Das Autocomplete nutzt `ngCombobox{:html}` | | |
| Das Autocomplete ist nur mit der Tastatur bedienbar | | |

> **Hinweis:** Die Ergebnisse unterscheiden sich je nach Tool und Modell. Vergleiche deine beiden Läufe, nicht dein Ergebnis mit dem deiner Nachbarperson.
