# Best Practices

This guide outlines recommended practices for using **Dom-Builder** effectively in real-world applications.

---

## Use Declarative Syntax

The declarative `$html.tag(...)` syntax is the core of Dom-Builder. It is more concise and readable than the old `new HtmlItem(...)` format.

### ✅ Do:

```js
$html.form({ id: "loginForm" },
  $html.label({ for: "username" }, "Username"),
  $html.input({ id: "username", type: "text" }),
  $html.button({ type: "submit" }, "Submit")
);
```

### ❌ Avoid:

```js
new HtmlItem("form", { id: "loginForm" },
  new HtmlItem("label", { for: "username" }, "Username"),
  new HtmlItem("input", { id: "username", type: "text" }),
  new HtmlItem("button", { type: "submit" }, "Submit")
);
```

---

## Prefer Reusable Component Functions

Encapsulate reusable DOM trees into functions.

```js
function inputField(label, id, type = "text") {
  return [
    $html.label({ for: id }, label),
    $html.input({ id, type })
  ];
}

$html.div({ class: "form" },
  inputField("Username", "username"),
  inputField("Password", "password", "password")
);
```

---

## Minimize Direct DOM Access

Let Dom-Builder handle DOM creation instead of manipulating DOM directly via `document.createElement()` or `innerHTML`.

---

## Use `observable()` for Reactive State

Reactive state is optional, but recommended for dynamic interfaces.

```js
const username = observable("guest");

const view = (() => $html.div(
  $html.input(username.bindToSource()),
  $html.p("Hello, ", username)
)).reupdate(username);
```

---

## Use `computed(...)` for Derived State

Encapsulate logic that depends on observables in `computed(...)` blocks.

```js
const count = observable(0);
const message = (() => `You clicked ${count()} times`).computed(count);

(() => $html.div(
  $html.button({ onclick: () => count.set(count() + 1) }, "Click Me"),
  $html.p(message)
)).reupdate(message);
```

---

## Use `recreate(...)` for Structural Changes

If you're managing dynamic children or structures, `recreate(...)` can help you re-render completely based on observable values.

```js
const list = observable(["Item 1", "Item 2"]);

const view = (() => $html.ul(
  list().map(text => $html.li(text))
)).recreate(list);
```

> \[!WARNING]
> Avoid using `recreate(...)` on elements requiring user interaction like `<input>` or `<textarea>`, as it fully recreates the node and loses state. Use `reupdate(...)` instead.

---

## Use `reupdate(...)` for Partial Updates

Use `reupdate(...)` to update the inner structure without destroying and recreating the entire node — ideal for focused inputs or stable identity.

```js
const message = observable("Hello");

const view = (() => $html.div(message())).reupdate(message);
```

---

## Handle Mutable Arrays with `.notify()`

When mutating arrays in observables (e.g. `push`, `splice`, etc.), notify the system explicitly.

```js
const items = observable(["A", "B"]);

function addItem(text) {
  items().push(text);  // Mutation
  items.notify();      // Required to trigger updates
}

const view = (() => $html.ul(
  items().map(item => $html.li(item))
)).recreate(items);
```

---

## Keep State Outside DOM

Avoid attaching state directly to DOM elements. Use observables or variables and let the DOM reflect that state.

---

## Avoid Over-Nesting

Too many deeply nested calls can become unreadable. Use helper functions or split large views into smaller parts.

---

## Test With Real DOM

Dom-Builder builds real DOM nodes, so you can append them into test containers or document fragments for testing.

```js
const view = $html.div("Test");
document.body.appendChild(view);
```

---

## Browser-Focused by Design

Dom-Builder is made to work directly via `<script>` in the browser. No bundlers, no frameworks — just drop in and go.
