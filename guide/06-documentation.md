# Publish documentation

## The live preview

Switch to **Docs** (Ctrl+Shift+4) or **Split** to see the documentation as readers will. It updates a moment after
each change. Choose a style at the top:

* **Treaty**: works offline and follows the app's light or dark theme. Selecting an operation or model scrolls the
  documentation to it.
* **Swagger UI**
* **ReDoc**

![The Docs view showing the Petstore API documentation in the Treaty style](images/06-docs.png)

Set the style you want to start with in **Settings › Documentation and mocking › Default style**.

## Export

**File › Export** (or **Export** on the designer toolbar):

* **Documentation (HTML)…** saves a single web page in the style you've chosen, ready to host or send.
* **Documentation (Markdown)…** saves a Markdown file, for a wiki, a repository or a docs site.

APIs split across several files are exported as one document.

## Tips for good documentation

* Give the API a description on the **Overview**, and every operation a summary.
* Describe your tags. They become the sections of the documentation.
* Add examples to models and responses. Readers rely on them, and the [mock server](07-mock-server.md) uses them too.
* Mark operations or models **Internal** to flag them as not for public use.
