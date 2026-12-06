Mach aus dem gemeinsamen Verständnis schriftliche Aufträge. Bleib in **derselben Session** wie beim Grilling, leere oder komprimiere sie nicht.

- **Spec schreiben** Rufe `/to-spec{:bash}` auf. Vor dem Schreiben schlägt der Agent vor, wo das Feature getestet wird (die Seams). Prüfe den Vorschlag und antworte darauf.

---

- **Spec lesen und korrigieren** Vergleiche sie mit deinen Antworten aus dem Grilling. Fehlt etwas, wurde etwas abgeschwächt oder erfunden? Was liegt außerhalb des Umfangs? Korrigiere die Spec, bis du sie unterschreiben würdest.

---

- **Tickets schneiden** Rufe `/to-tickets{:bash}` in derselben Session auf. Der Agent schlägt eine Aufteilung vor und befragt dich dazu.

---

- **Schnitt prüfen und freigeben** Frage bei jedem Ticket: Was kann ich vorführen, wenn es fertig ist? Ist jedes Ticket ein vertikaler Slice oder nur eine Schicht? Ergibt die Reihenfolge Sinn? Fasse zusammen oder teile, bis es passt, und gib erst dann frei.

---

- **Offene Fragen markieren** Hat ein Ticket noch offene Fragen, darf der Agent es nicht auf `ready-for-agent{:bash}` setzen. Er vergibt stattdessen das Label `needs-triage{:bash}`.

---

- **Kontext beobachten** Wie voll ist das Context Window dieser Session jetzt? Was davon wüsste eine neue Session, und woher?
