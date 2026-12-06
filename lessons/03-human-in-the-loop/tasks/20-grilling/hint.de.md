- **Skills installieren** Ersetze den Agentennamen durch deinen: `claude-code{:bash}`, `cursor{:bash}`, `github-copilot{:bash}` (auch für VS Code) oder `opencode{:bash}`. Fragt der Installer nach dem Installation Scope, wähle **Project**. Fragt er nach der Installation Method, wähle die Kopier-Option.

```bash
git switch main
npx skills@latest add mattpocock/skills -a claude-code \
  -s setup-matt-pocock-skills grill-with-docs grilling domain-modeling \
     to-spec to-tickets implement tdd codebase-design code-review triage
```

Die Liste enthält mehr Skills, als du selbst aufrufst: `/grill-with-docs{:bash}` braucht `grilling{:bash}` und `domain-modeling{:bash}`, `/implement{:bash}` braucht `tdd{:bash}` und `code-review{:bash}`.

---

- **Projekt einmalig einrichten** Rufe den Skill am Anfang deiner Nachricht auf: `/setup-matt-pocock-skills{:bash}` in Claude Code und VS Code, `@setup-matt-pocock-skills{:bash}` in OpenCode. Bei anderen Tools hilft deren Dokumentation. Das gilt für alle Skills in den folgenden Aufgaben. Antworte so:

| Frage | Antwort |
|-------|---------|
| Issue tracker | Local Markdown (der Skill schlägt eventuell GitHub vor, weil dein Repository dort liegt) |
| Triage labels | Die Standard-Labels behalten |
| Domain docs | Single context, falls er überhaupt fragt |
| Welche Datei anlegen, falls er fragt | `CLAUDE.md` für Claude Code, sonst `AGENTS.md` |

Prüfe den Entwurf, lass den Agenten ihn schreiben und committe.

```bash
git add -A
git commit -m "chore: set up agent skills"
```

---

- **Grilling starten** Zuerst der Skill-Aufruf, danach die Anforderung, in derselben Nachricht. Prüfe, ob der Agent `grilling{:bash}` und `domain-modeling{:bash}` lädt. Kommen alle Fragen auf einmal und ohne Empfehlungen, frage den Agenten, welche Skills er geladen hat.

---

- **Fragen beantworten** Die Fragen kommen in Runden und sind nummeriert, du kannst also so antworten: "1 yes, 2 no, because ...". Verstehst du eine Frage nicht, frag zurück. Wird die Zeit knapp, sag, welche Themen du aus dem Umfang nimmst. Eventuell entstehen eine `GLOSSARY.md` und Dateien in `docs/adr/`, das ist gewollt.

---

- **Mit deinen Notizen vergleichen** Lege beide Listen nebeneinander und markiere, was nur in einer davon steht.
