# Try your API in the Playground

The **Playground** (Ctrl+4) sends real HTTP requests, built from your description, to the mock server or to a real
server, and checks each response against your contract.

## Send a request

1. Open **Playground**, or choose **Try it** on an operation in the Designer.
2. Pick an operation on the **Operations** tab. Treaty fills in the URL, required parameters with their examples,
   a request body and the sign-in your description asks for.
3. Choose an **Environment** at the top: **Local mock** (the [mock server](07-mock-server.md), start it with F5),
   or one environment for each server in your description.
4. Press **Send** (**Ctrl+Enter**).

The response shows its status, time and size, with **Body**, **Headers** and **Schema check** tabs.
**Schema check** compares the response with what your description promises, and lists anything that doesn't match.

![The Playground after sending GET /pets to the local mock: 200 OK with two pets in the body](images/08-playground.png)

## Edit the request

* The method and the URL can be changed directly. URLs use `{{variables}}` from the environment, such as
  `{{baseUrl}}`. An unknown variable is pointed out under the URL.
* **Parameters** and **Headers**: tick a row to send it, untick it to leave it out, or add your own.
* **Sign-in**: **Bearer** (a token), **Basic** (username and password) or **ApiKey** (a name and a value). Values can
  use variables such as `{{token}}`. They stay on your computer. The Local mock environment's token is `mock-token`.
* **Body**: JSON, text or form fields.

## Keep requests

* **History** lists every request you send, with its status, so you can open it again (up to 200).
* The save button beside **Send** keeps a request, with its parameters, headers and body, on the **Saved** tab.
* **Export as Postman collection** (the button beside the Environment box) saves every request in a collection file.

## Turn a request into code

The **Code** tab shows the current request as code you can copy: cURL, an HTTP file (.http), PowerShell, C#,
JavaScript, Python, Java, Go, Rust, PHP, Kotlin, Swift, Dart, Delphi or C++Builder.
