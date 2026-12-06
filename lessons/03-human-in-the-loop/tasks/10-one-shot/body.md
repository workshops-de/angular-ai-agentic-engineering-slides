Give the agent a requirement as one single prompt, without any process. Then find out what it decided for you. Work in the example app from the playground setup.

- **Start from a clean state** Create the branch `one-shot{:bash}` from `main{:bash}`. Start the book API and the app. Switch off the skills you wrote in the previous lesson.

---

- **Send the requirement** Start a **new session** and send exactly this prompt. Call no skill. If the agent asks you something, tell it to decide on its own.

> I want a reading board. I search for a book and drag it onto the board. There I see what I still want to read, what I am reading right now and what I have finished reading. Everything stays local in the browser. Use the Angular CDK for drag and drop.

---

- **Try the app** Use the reading board in the browser like someone who sees it for the first time.

---

- **Note the silent decisions** Which decisions did the agent make for you without telling you or asking? Look at the app and at the code. Keep your notes **outside** of the project, you need them in the next task.

---

- **Keep the branch** Commit the result on `one-shot{:bash}` and switch back to `main{:bash}`. Do not merge the branch, it stays for comparison.
