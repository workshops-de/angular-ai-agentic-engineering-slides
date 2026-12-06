- **Zwei Branches vorbereiten** Führe diese Befehle bei sauberem Arbeitsverzeichnis aus.

```bash
git switch -c without-skill
git switch main
git switch -c with-skill
```

---

- **Lauf ohne Skill** Prüfe, dass es im Projekt weder einen Skill-Ordner noch eine `AGENTS.md` gibt. Committe mit `git add -A{:bash}`, damit neue Dateien dabei sind.

---

- **Lauf mit Skill** Installiere den Skill und wähle `angular-developer{:bash}` und dein Tool aus.

```bash
npx skills add https://github.com/angular/skills
```

Rufe ihn am Anfang deines Prompts auf: `/angular-developer{:bash}` in Claude Code und VS Code, `@angular-developer{:bash}` in OpenCode. Bei anderen Tools hilft deren Dokumentation.

---

- **Mit der Scorecard vergleichen** Das ist eine mögliche Lösung. Nutze sie als Referenz, dein Ergebnis darf anders aussehen.

```ts
// create-book.ts
import { httpResource } from '@angular/common/http';
import { Component, computed, signal } from '@angular/core';
import { form, FormField, required } from '@angular/forms/signals';
import { Combobox, ComboboxPopup, ComboboxWidget } from '@angular/aria/combobox';
import { Listbox, Option } from '@angular/aria/listbox';

interface Publisher {
  id: string;
  name: string;
}

@Component({
  selector: 'app-create-book',
  imports: [FormField, Combobox, ComboboxPopup, ComboboxWidget, Listbox, Option],
  templateUrl: './create-book.html',
})
export class CreateBook {
  readonly model = signal({ title: '', publisher: '' });

  readonly bookForm = form(this.model, (path) => {
    required(path.title, { message: 'Title is required' });
    required(path.publisher, { message: 'Publisher is required' });
  });

  readonly publishers = httpResource<Publisher[]>(() => '/api/publishers');

  readonly filtered = computed(() => {
    const list = this.publishers.hasValue() ? this.publishers.value() : [];
    const term = this.model().publisher.toLowerCase();
    return list.filter((p) => p.name.toLowerCase().includes(term));
  });

  readonly expanded = signal(false);

  select(names: string[]) {
    const [publisher] = names;
    if (publisher) {
      this.model.update((book) => ({ ...book, publisher }));
      this.expanded.set(false);
    }
  }
}
```

```html
<!-- create-book.html -->
<label for="title">Title</label>
<input id="title" [formField]="bookForm.title" />
@if (bookForm.title().touched()) {
  @for (error of bookForm.title().errors(); track error.kind) {
    <p role="alert">{{ error.message }}</p>
  }
}

<label for="publisher">Publisher</label>
<input
  id="publisher"
  ngCombobox
  #combobox="ngCombobox"
  [formField]="bookForm.publisher"
  [(expanded)]="expanded"
/>
<ng-template ngComboboxPopup [combobox]="combobox">
  <ul
    ngComboboxWidget
    ngListbox
    #listbox="ngListbox"
    [activeDescendant]="listbox.activeDescendant()"
    (valueChange)="select($event)"
  >
    @for (publisher of filtered(); track publisher.id) {
      <li ngOption [value]="publisher.name" [label]="publisher.name">
        {{ publisher.name }}
      </li>
    }
  </ul>
</ng-template>
@if (bookForm.publisher().touched()) {
  @for (error of bookForm.publisher().errors(); track error.kind) {
    <p role="alert">{{ error.message }}</p>
  }
}
```
