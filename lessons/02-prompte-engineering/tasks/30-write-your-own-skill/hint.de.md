- **Trigger festlegen** Eine gute `description{:bash}` nennt die Aufgabe und den Anlass: _Creates ... Use when the user asks for ..._

---

- **Skill schreiben** Der Ordnername muss zu `name{:bash}` passen. Erlaubt sind Kleinbuchstaben, Ziffern und Bindestriche. Lege den Ordner dorthin, wo dein Tool Skills sucht, zum Beispiel `.claude/skills/`, `.agents/skills/`, `.opencode/skills/`, `.github/skills/` oder `.cursor/skills/`. Prüfe die Dokumentation deines Tools.

```md
<!-- mein-skill/SKILL.md -->
---
name: mein-skill
description: <Was er tut>. Use when <Anlass>.
---

# <Titel>

<Deine eigenen, konkreten Anweisungen>
```

---

- **Vergleichen** Entferne den Skill-Ordner für den Lauf ohne Skill oder benenne ihn um.

---

- **Trigger testen** Sende die Prompts, **ohne** den Skill explizit aufzurufen, und beobachte, ob er geladen wird. Beispiel für einen Code-Review-Skill: _Review my changes in the loan service_ soll ihn aktivieren, _Fix the typo in the header_ darf es nicht.
