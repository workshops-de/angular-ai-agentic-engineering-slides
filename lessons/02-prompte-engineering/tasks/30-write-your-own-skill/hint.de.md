- **Trigger festlegen** Eine gute `description{:bash}` nennt die Aufgabe und den Anlass: _Creates ... Use when the user asks for ..._

---

- **Skill schreiben** Der Ordnername muss zu `name{:bash}` passen. Erlaubt sind Kleinbuchstaben, Ziffern und Bindestriche. Lege den Ordner dorthin, wo dein Tool Skills sucht, zum Beispiel `.claude/skills/`, `.agents/skills/`, `.opencode/skills/`, `.github/skills/` oder `.cursor/skills/`. Prüfe die Dokumentation deines Tools.

```md
<!-- nx-library/SKILL.md -->
---
name: nx-library
description: Creates an Nx library following our architecture rules. Use when the user asks for a new library or feature module.
---

# Nx library

## Steps

1. Ask for the domain and the library type if they are missing.
2. Generate the library with the Nx generator. Never create the folders by hand.
3. Read references/boundaries.md and check the imports.
4. Run lint and fix all violations before you finish.
```

---

- **Vergleichen** Entferne den Skill-Ordner für den Lauf ohne Skill oder benenne ihn um.

---

- **Trigger testen** Sende die Prompts, **ohne** den Skill explizit aufzurufen, und beobachte, ob er geladen wird. Beispiel für einen Skill zu Nx-Libraries: _Create a library for loans_ soll ihn aktivieren, _Fix the typo in the header_ darf es nicht.
