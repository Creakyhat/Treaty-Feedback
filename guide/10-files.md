# Work with files

## Open and save

* **File › Save** (Ctrl+S) and **Save as…** (Ctrl+Shift+S) save YAML or JSON.
* **File › Open recent** lists the files and folders you've used lately.
* If the file is changed by another program while it's open, Treaty asks whether to **Reload** it or
  **Keep mine**.
* If Treaty closes unexpectedly, the next start offers your unsaved work: **Open the copy** or **Discard it**.

## Open a project folder

**Open a folder…** (Ctrl+Shift+O) finds every OpenAPI description in a folder and its subfolders, so you can move
between the APIs in a project. Use **Scan again** after adding files.

## APIs split across several files

Large APIs often keep models or paths in separate files and refer to them with `$ref`, such as
`$ref: ./models/user.yaml`. Treaty follows these references:

* The document switcher at the top of the explorer shows the files this document references and the files that
  reference it (**+N**). Pick one to open it.
* A reference to another file shows a card: **Open** goes to the file, and **Make an editable copy** brings the
  definition into this document.
* Validation, the mock server, the Playground and documentation export all use the whole API, not only the open file.

**Try it:** **File › Open example… › Split across files**.
