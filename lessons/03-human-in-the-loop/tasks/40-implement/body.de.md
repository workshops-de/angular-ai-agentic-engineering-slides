Baue deine Tickets eines nach dem anderen. Ziel sind ein oder zwei fertige und geprüfte Tickets, **nicht** das ganze Board.

- **Branch anlegen** `/implement{:bash}` committet auf den aktuellen Branch. Lege den Branch `reading-board{:bash}` von `main{:bash}` an und committe dort die Spec, die Tickets und die Dokumente aus dem Grilling.

---

- **Ausgangslage kennen** Führe die Projektprüfungen einmal aus, bevor der Agent etwas ändert. Notiere, was schon jetzt fehlschlägt.

---

- **Ein Ticket implementieren** Starte eine **neue Session** und rufe `/implement{:bash}` mit dem ersten Ticket auf, das nicht blockiert ist. Stimme die Seams ab, wenn der Agent fragt, und achte darauf, ob ein Test erst fehlschlägt, bevor er grün wird.

---

- **Ergebnis prüfen** Verlass dich nicht auf "fertig". Führe die Prüfungen selbst aus, lies die Befunde aus dem Review und entscheide, welche davon zutreffen, und prüfe die App gegen die Akzeptanzkriterien des Tickets.

---

- **Ticket abschließen** Der Skill schließt es nicht für dich ab. Hake die Kriterien ab, die wirklich erfüllt sind, vermerke den Stand in der Ticketdatei und committe.

---

- **Nächstes Ticket** Starte wieder eine **neue Session** und mach mit dem nächsten Ticket weiter.

---

- **Auswerten** Was wusste die neue Session ohne eure Unterhaltung aus dem Ticket, und was hat gefehlt? Vergleiche das Ergebnis und den Weg dorthin mit dem Branch `one-shot{:bash}`.
