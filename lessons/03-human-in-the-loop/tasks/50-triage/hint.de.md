- **Partner:in testen lassen** Stelle sicher, dass API und App laufen.

```bash
git switch reading-board
npx bookmonkey-api   # first terminal
npm start            # second terminal
```

Vielleicht ist erst ein Teil des Boards gebaut. Sag deinem Gegenüber, was deine fertigen Tickets abdecken.

---

- **Meldung erhalten** Lege eine neue Datei in `.scratch/<feature>/issues/` mit der nächsten freien Nummer an, zum Beispiel `07-<short-title>.md`.

```markdown
# 07: <short title>

**Status:** needs-triage

What I did:
What I expected:
What happened instead:
```

Bei einem Wunsch beschreibst du, was du tun möchtest und warum.

---

- **Triage ausführen** Übergib den Pfad der Datei.

```bash
/triage .scratch/<feature>/issues/07-<short-title>.md
```

---

- **Entscheiden** Der Agent empfiehlt eine Kategorie (`bug{:bash}` oder `enhancement{:bash}`) und einen Status und wartet dann auf dich. Einen Fehler versucht er nachzustellen. Zu offenen Punkten kann er dich auch befragen. Diese Status gibt es:

| Status | Bedeutung |
|--------|-----------|
| `needs-triage{:bash}` | Muss noch bewertet werden |
| `needs-info{:bash}` | Wartet auf die meldende Person |
| `ready-for-agent{:bash}` | Klar genug für einen Agenten |
| `ready-for-human{:bash}` | Ein Mensch muss es umsetzen |
| `wontfix{:bash}` | Wird nicht umgesetzt |

---

- **Ergebnis prüfen** Öffne die Datei erneut. Schau auf die Zeile _Status_ und den Abschnitt _Comments_. Bei `ready-for-agent{:bash}` steht dort ein Auftrag für den Agenten. Ein abgelehnter Wunsch wird zusätzlich im Ordner `.out-of-scope/` festgehalten.

---

- **Rollen tauschen** Beginne wieder beim ersten Schritt.
