# Get started

## The Home screen

Treaty opens on **Home** (Ctrl+0 brings you back). From there you can:

![The Home screen, with Start actions on the left and Recent files on the right](images/01-home.png)

| Choose | To |
|---|---|
| **Create a new API** (Ctrl+N) | Start a new description: give it a **Title** and a **Version**, and optionally a **Summary**, a **Description** and the **OpenAPI version** (3.0, 3.1 or 3.2). Contact, licence and terms of service can be added later on the Overview page |
| **Open a file…** (Ctrl+O) | Open a YAML or JSON description, OpenAPI 3.0, 3.1 or 3.2 |
| **Open a folder…** (Ctrl+Shift+O) | Find every API description in a project folder |
| **Open an example…** | Explore a sample API (see below) |

You can also drop a .yaml or .json file anywhere on the window. **Recent files** and **Recent folders** are listed
underneath. **Remove from list** takes one off the list; the file itself is never touched.

## Examples to explore

**File › Open example…** opens a read-only sample. Save it with **Save as…** to keep your own copy.

| Example | Good for |
|---|---|
| **Petstore** | A first look round |
| **Users (mock scenarios)** | The [mock server](07-mock-server.md) and custom scenarios |
| **Bookstore** | OpenAPI 3.1 |
| **Events** | OpenAPI 3.2 |
| **Commerce platform** | A large API |
| **Split across files** | [APIs in several files](10-files.md) |
| **Petstore v2** | [Comparing versions](09-compare.md) with Petstore |
| **Problems** | [Validation and quick fixes](05-validation.md) |

## Find your way around

The rail on the left switches between the main pages:

| Page | Shortcut | What it's for |
|---|---|---|
| **Designer** | Ctrl+1 | Edit the API: the explorer tree on the left, the selected item in the middle |
| **Model canvas** | Ctrl+2 | See and arrange your models as a diagram |
| **Mock server** | Ctrl+3 | [Mock the API](07-mock-server.md) |
| **Playground** | Ctrl+4 | [Send requests](08-playground.md) |
| **Compare** | Ctrl+5 | [Find breaking changes](09-compare.md) |

In the Designer, the switch at the top changes between **Design**, **YAML**, **Split** and **Docs** (see
[views](04-views.md)). The status bar shows the quality score and the number of problems.

## Go to anything

Press **Ctrl+K** (or Ctrl+Shift+P) and start typing to jump to any operation, model or command. It's the
quickest way round a large API.

## Undo

Every change in every view can be undone with **Ctrl+Z** and redone with **Ctrl+Y**. The Edit menu says what
the next undo will do. **Alt+Left** and **Alt+Right** go back and forward through the items you've looked at.
