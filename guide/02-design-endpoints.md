# Design endpoints

## The explorer

The tree on the left of the Designer shows your API: **Overview**, **Paths** (grouped by tag, with untagged
operations under **No tag**), **Webhooks**, **Models**, **Components** and **Security**. Use the buttons at the top
to switch between **Group paths by tag** and **List paths in order**, to **Collapse all**, or to search paths,
operations and models (**Ctrl+F**).

Right-click any item for its actions: **Add …**, **Rename…** (F2), **Duplicate** (Ctrl+D), **Copy as YAML**,
**Paste**, **Move up** / **Move down** (Alt+Up / Alt+Down), **Go to YAML** and **Remove** (Delete).

## The Overview

Select **Overview** (or the API's name) to edit the API as a whole:

* **Details**: title, version, description, contact, licence and terms.
* **Servers**: **Add server…** for each place the API runs. Each server has a **URL**, a **Name** and a
  **Description**, and can have **Variables**, such as `{region}`. **Mock server** adds the local
  [mock server](07-mock-server.md) as a server.
* **Tags**: **Add tag…** to describe each group of operations. Tags that operations use but you haven't described
  are listed underneath. Click one to add it.

![The Overview page of the Petstore API, with the explorer tree on the left](images/02-overview.png)

## Add a whole resource at once

The quickest way to start is **Add resource…** (in the Edit menu, on the toolbar, or by right-clicking **Paths**).
Give the resource a singular name such as *Order*, list its properties (an `id` is added for you), and choose
whether to include **Update (PUT)**, **Delete** and **Pagination**. Treaty adds:

* `Order` and `OrderInput` models
* `GET /orders` and `POST /orders`
* `GET /orders/{orderId}`, plus `PUT` and `DELETE` if you chose them
* sensible responses (including 404 and a shared `Problem` error), an `Orders` tag, operation IDs, summaries and
  examples

Everything it adds is ordinary OpenAPI you can change afterwards.

![The Add a resource dialog for a Product resource, listing the operations it will add](images/02-resource.png)

## Add a path or an operation yourself

* On the **Paths** page, type a path such as `/orders/{orderId}` and click **Add path**, or right-click
  **Paths** › **Add path…**.
* Right-click a path › **Add GET operation** (or PUT, POST…), or click one of the missing methods on an operation's
  page.

## Edit an operation

Select an operation to see its page:

* **Summary**, **Operation ID**, **Description**, **Tags**, and the **Deprecated** switch. **Internal** marks it
  `x-internal`. **Try it** opens it in the [Playground](08-playground.md).
* **Parameters**: add **Path**, **Query**, **Header** or **Cookie** parameters, or reuse a **Shared…** one.
  Edit the name, type, required flag and description straight in the row.
* **Request body**: **Add a request body**, choose its media type, and pick a **Model** (or **Change** it to
  define the body here instead).
* **Responses**: **Add response** and choose a status code (or type another, such as `418` or `4XX`). Select a
  code to edit its description, **Header**s, **Link**s and body.
* **More**: security, servers for this operation, callbacks and further documentation.

![The POST /pets operation page, with summary, operation ID, tags, parameters and request body](images/02-operation.png)

## Settings for a row

Rows show the settings you use most. For the rest (formats, limits, defaults, styles and so on) select the row
and press **Alt+Enter**, or click its ⚙ button. The **Settings** sidebar opens on the right. Press Alt+Enter again
to close it.

![The Settings sidebar for the name property of the NewPet model](images/03-settings-sidebar.png)

## Reuse instead of repeating

* **Make reusable…** (in a row's **More actions** menu) moves a parameter, response or schema into Components
  and refers to it from here. Other operations can then pick it with **Shared…**.
* **Make an editable copy** turns a shared item into a local one you can change on its own.
* **Share with every operation on this path** moves a parameter up to the path.

Renaming a shared item (F2) updates every reference to it, as does renaming a tag, a security scheme or a path
variable.

## Sign-in (security)

Select **Security** and choose **Add sign-in method**: **Bearer token (JWT)**, **API key (header)**,
**OAuth 2.0** or **HTTP Basic**. Methods marked **Default** apply to every operation unless an operation says
otherwise under **More › Security**.

## Extensions

**Add extension…** adds a custom `x-` field (for tools that read your API) to the API, a server, tag,
operation or model. Type the name without `x-` and a value: text, a number, true/false or JSON.
