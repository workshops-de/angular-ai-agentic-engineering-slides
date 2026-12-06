- **Prepare two branches** Run these commands on a clean working tree.

```bash
git switch -c without-skill
git switch main
git switch -c with-skill
```

---

- **Run without the skill** Check that no skill folder and no `AGENTS.md` exists in the project. Commit with `git add -A{:bash}` so that new files are included.

---

- **Run with the skill** Install the skill and select `angular-developer{:bash}` and your tool.

```bash
npx skills add https://github.com/angular/skills
```

Call it at the start of your prompt: `/angular-developer{:bash}` in Claude Code and VS Code, `@angular-developer{:bash}` in OpenCode. For other tools, check their documentation.

---

- **Compare with the scorecard** This is one possible solution. Use it as a reference, your result may look different.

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
