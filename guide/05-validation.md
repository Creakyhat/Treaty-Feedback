# Fix problems

Treaty checks your API as you work: the OpenAPI specification itself, plus good-practice rules for naming,
documentation, examples and consistency.

## See the problems

* The status bar shows **Quality NN/100** and the number of errors and warnings. **View › Problems** opens the
  **Problems** panel (**Ctrl+Shift+M**).
* **F8** goes to the next problem and **Shift+F8** to the previous one.
* Each page also shows how many problems it has.

![The Problems panel listing three messages for the Petstore API, two with an Add 401 response quick fix](images/05-problems.png)

In the **Problems** panel:

* Toggle errors, warnings and messages on and off, or **Search problems**.
* Click a problem to go to it. Click a column heading to sort.
* Where Treaty knows the fix, the **Quick fix** column offers it. Click it to apply it.
* **Fix all** (or **Tools › Fix all problems**) applies every available quick fix at once. You can undo it with Ctrl+Z.

## The quality score

The score starts at 100. Each rule costs up to 10 points per error, 3 per warning and 1 per message, and counts
at most three of its own problems, so one repeated issue can't swamp the score. Hints don't count.

## Choose how strict to be

In **Settings › Validation**:

![Settings › Validation, with the rule set, naming convention and the list of built-in rules](images/05-validation-settings.png)

* **Rule set**:
  * **Recommended**: OpenAPI compliance plus sensible best practices. A good default.
  * **Strict**: every rule, with documentation and naming issues raised to warnings.
  * **Minimal**: only problems that break the specification or tooling.
* **Naming convention**: **Auto** follows the style your API already uses, or choose camelCase, snake_case,
  PascalCase or kebab-case for properties and query parameters.
* **Built-in rules**: search the rules by id or title to see what each one checks.

**Try it:** **File › Open example… › Problems** has plenty to fix.
