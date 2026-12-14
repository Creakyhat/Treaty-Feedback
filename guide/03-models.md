# Build models

Models are the schemas your requests and responses use, kept under **Models** in the explorer.

## Add a model

* On the **Models** page (or right-click **Models**) choose **Add model…**. Give it a **Name** and, if you like, a
  **Description**, then add its properties: each has a name, a type, a format or list of values, and whether
  it's required. A live **Example** shows what it will look like.
* Already have some JSON? On a model's **Properties** tab, **From example…** creates properties from a JSON sample.

## Edit a model

Select a model to see its page:

* **Properties**: **Add property** (Ctrl+Enter), then edit the **Name**, **Type**, **Req**(uired),
  **Description** and **Rules** straight in the row. Types include string, integer, number, boolean, object,
  array, enum, or any of your models. Use **Add inside** for nested objects, and drag rows (or Alt+Up / Alt+Down)
  to reorder them.
* **Example(s)**: **Add example** starts from a generated example you can change.
* **Extensions**: custom `x-` fields.
* **Model settings**: the model's own type, whether it can be null, and its rules.
* **Used by** lists every place the model is used. **Not used yet** means nothing refers to it.

![The NewPet model page, with its properties table](images/03-model.png)

Formats, limits, patterns and other rarer settings are in the **Settings** sidebar: select a property and press
**Alt+Enter**.

## Point to another model

Where a property or body refers to another model, a card shows **Refers to** with these choices:

* **Open** goes to that model.
* **Make an editable copy** replaces the reference with a copy you can change here.
* **Or use a shared one…** points to a different model.

## The model canvas

**Model canvas** (Ctrl+2) draws your models as cards, with lines for references, lists and
allOf/oneOf/anyOf compositions.

![The model canvas showing the Petstore models and the links between them](images/03-canvas.png)

* Drag cards anywhere, drag the background to pan, and use Ctrl+mouse wheel to zoom.
* **Arrange** lays them out automatically. **Fit to window** shows them all.
* Right-click a card to **Add property…**, **Edit in designer**, **Link to** another model (as one or as a list),
  or **Remove model**.
* **Filter models** shows only the ones you're interested in.
