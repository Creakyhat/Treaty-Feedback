# Run a mock server

The mock server answers requests to your API from your own computer, using the examples and schemas in your
description. Front-end and client work can start before the real back end exists. Nothing leaves your machine:
the server only listens on `localhost`.

## Start and stop it

* Press **F5** (or **Tools › Start mock server**, or **Start** on the **Mock server** page, Ctrl+3).
* Press **Shift+F5** to stop it.

While it runs, the status bar and the page header show **Running on http://localhost:4010**, and the Mock server
icon in the left rail has a green badge. **Copy URL** puts the address on the clipboard.

![The Mock server page running on localhost:4010, with a scenario for each operation and the request log](images/07-mock-server.png)

The port is **4010** unless you change it: in the **Port** box on the Mock server page (while the server is stopped),
or in **Settings › Documentation and mocking › Port**.

## What it answers with

Each operation answers with its first success example, or with one generated from its schema. To return something
else, pick a **scenario** for that operation in the **Scenarios** list:

| Scenario | Where it comes from |
|---|---|
| **Success** | The lowest 2xx response, with its first example (or a generated one) |
| **Example: *name*** | Each named example on the success response |
| **Empty list** | Offered when the success response is an array |
| ***status description*** (e.g. **404 Not found**) | Each error response in your description (`default` answers as 500, `4XX` as 400) |
| **Server error** | A generic 500, if your description has no 500 response of its own |
| Your own scenarios | The `x-mock-scenarios` extension on the operation (see below) |

### Add your own scenarios

Add `x-mock-scenarios` to an operation. Each scenario can set `name`, `description`, `status`, `example` (the name
of an example), `body`, `headers` and `delayMs`:

```yaml
x-mock-scenarios:
  - name: Slow network
    description: Sample data after a 1.5 s delay.
    status: 200
    example: sampleUsers
    delayMs: 1500
  - name: Maintenance
    status: 503
    headers: {Retry-After: '120'}
    body: {title: Service Unavailable, status: 503, detail: Back in 2 minutes.}
```

Open **File › Open example… › Users (mock scenarios)** to try a complete example.

### Choose a scenario from the client

A single request can ask for a scenario without changing the setting in Treaty:

* `X-Mock-Scenario: Maintenance` picks a scenario by name (or `?__scenario=Maintenance` in the query string).
* `Prefer: code=404` returns that status; `Prefer: example=sampleUsers` returns that example.
* `X-Mock-Delay: 500` adds a delay in milliseconds.

## Settings on the Mock server page

| Setting | What it does |
|---|---|
| **Response delay** | Adds 0–5000 ms to every response |
| **Random error rate** | That share of requests fails with a 500 "Simulated failure" |
| **Simulate authentication** (on) | Requests without the credentials your security schemes require get **401** |
| **Validate requests** (on) | Bodies and required parameters are checked against your description; invalid requests get **400** with the reasons |
| **Remember changes** (off) | POST, PUT, PATCH and DELETE change the data, and later requests see the change. **Reset stored data** starts again |
| **Allow browser requests (CORS)** (on) | Lets web pages on other origins call the mock |

## The request log

Every request appears in the **Request log**: time, method, path, status, duration and the scenario that answered
(or *Auth simulation*, *Request validation*, *Random error*, *Stateful*). **Clear** empties it. The latest 500
requests are kept.

**Tip:** the [Playground](08-playground.md) has a **Local mock** environment, so you can call the mock server
without any other tool.
