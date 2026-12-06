- **Sauber starten** Führe die Befehle bei sauberem Arbeitsverzeichnis aus. API und App brauchen jeweils ein eigenes Terminal.

```bash
git switch main
git switch -c one-shot
```

```bash
# first terminal, the API runs on http://localhost:4730
npx bookmonkey-api
```

```bash
# second terminal, the app runs on http://localhost:4200
npm start
```

Zum Abschalten eines Skills nutzt du die Skill-Einstellungen deines Tools. Alternativ ergänzt du `disable-model-invocation: true{:yaml}` im Frontmatter seiner `SKILL.md`. Claude Code, VS Code und OpenCode greifen dann nicht mehr von selbst darauf zu. Bei anderen Tools hilft deren Dokumentation. Schau auch bei deinen persönlichen Skills nach, nicht nur bei denen im Projekt.

---

- **Anforderung senden** Starte einen neuen Chat bzw. eine neue Session, damit nichts aus früherer Arbeit im Kontext liegt. Schalte keinen Planungsmodus ein.

---

- **App ausprobieren** Öffne http://localhost:4200. Startet die App nicht, gib dem Agenten die Fehlermeldung. Ergänze keine neuen Anforderungen.

---

- **Stille Entscheidungen notieren** Geh durch die App und frage dich bei jedem Verhalten: Habe ich das verlangt? Lies danach die geänderten Dateien mit derselben Frage.

```bash
git status
git diff
```

---

- **Branch behalten** Nutze `git add -A{:bash}`, damit neue Dateien dabei sind.

```bash
git add -A
git commit -m "feat: reading board as one-shot"
git switch main
```
