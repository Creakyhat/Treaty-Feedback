# Design, YAML, Split and Docs views

The switch at the top of the Designer shows the same API four ways. Changes in one appear in the others at once.

| View | Shortcut | Use it to |
|---|---|---|
| **Design** | Ctrl+Shift+1 | Edit with forms and tables |
| **YAML** | Ctrl+Shift+2 | Edit the text directly |
| **Split** | Ctrl+Shift+3 | See both side by side |
| **Docs** | Ctrl+Shift+4 | See the live documentation (see [Publish documentation](06-documentation.md)) |

![Split view: the POST /pets operation in the designer beside its YAML](images/04-split.png)

## Editing YAML (or JSON)

The code editor marks problems as you type and folds sections.

* **Follow the cursor**: as you move through the YAML, the matching item is selected in the explorer and the
  designer. Turn this off in **Settings › Editor**.
* **Syntax errors**: while the text can't be read, the designer keeps showing the last valid version until you fix it.
* **Go to YAML** (right-click an item in the explorer) jumps to its text.

**Settings › Editor** also sets the **Font size** and **Show minimap**.

## YAML or JSON?

Treaty edits both. **File › Convert YAML ⇄ JSON** switches the current document from one to the other.
