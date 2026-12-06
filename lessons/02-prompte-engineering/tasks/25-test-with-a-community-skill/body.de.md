Erzeuge mit dem Skill `angular-testing{:bash}` von Marmicode einen Component-Test im Vitest Browser Mode. Den Test schreibst du nicht selbst. Arbeite auf deinem Branch `with-skill{:bash}` mit dem Buchformular aus der ersten Aufgabe.

- **Vor dem Installieren prüfen** Lass dir die Skills aus `marmicode/skills` auflisten und lies die `SKILL.md` von `angular-testing{:bash}`. Wer hat ihn geschrieben, was trägt er dem Agenten auf, enthält er Skripte?

---

- **Skill installieren** Füge nur `angular-testing{:bash}` zu deinem Projekt hinzu und starte eine **neue Session**.

---

- **Den Agenten den Test schreiben lassen** Rufe den Skill explizit auf und übergib diesen Testfall. Weichen deine Labels oder Meldungen ab, verwende deine.

> Test the create book form in Vitest Browser Mode.
> Given the publishers Manning, O'Reilly and Packt.
> When I type "man" into the field Publisher and choose the suggestion with the keyboard only,
> then the field Publisher contains "Manning".
> When I leave the field Title empty and move on, then I see "Title is required".

---

- **Beim Ausführen zusehen** Führe den Test mit sichtbarem Browser aus und beobachte, was passiert.

---

- **Ergebnis prüfen** Bedient der Test das Formular so wie ein Mensch? Womit ersetzt er den Server? Hast du ihn aus dem richtigen Grund scheitern sehen?

> **Hinweis:** Ein fehlschlagender Test kann ein echter Fund sein. Korrigiere das Formular, nicht die Erwartung.
