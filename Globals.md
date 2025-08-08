# DOM Builder API — Technical Documentation

The DOM Builder API provides a **type-safe, namespace-aware** set of factory functions for creating DOM elements in a concise, declarative style.
It also supports **custom XML namespaces**, camelCase tag name mappings, and mixed attribute/child arguments.

---

## **Type Utilities**

### **`CamelCase<S>`**

**Type-level transformation** that converts a `kebab-case` string into `camelCase`.

| Parameter | Description                      |
| --------- | -------------------------------- |
| `S`       | A kebab-case string literal type |

**Example**

```ts
type T = CamelCase<'my-element'>; // "myElement"
```

**Usage**

* Automatically applied when generating builder method names from tag names.
* Converts HTML/SVG/MathML tag names into idiomatic JavaScript-style method names.

---

## **Core Types**

### **`Attribute`**

Represents an element’s **attributes** and **event handlers**.

```ts
type Attribute = Record<string, any>;
```

* Keys: attribute names (e.g., `"class"`, `"id"`, `"style"`, `"onClick"`)
* Values: strings, numbers, booleans, functions (for events), etc.

---

### **`Child`**

Represents **any valid child node** that can be appended to an element.

```ts
type Child = any;
```

Possible values:

* `string` (text content)
* `Node` (DOM element)
* `baseObservable` (reactive binding)
* Arrays of the above

---

## **`DomBuilders` Interface**

A **namespace → tag builder** mapping.

For each namespace, tag names are:

1. **Taken from the DOM type maps** (`HTMLElementTagNameMap`, `SVGElementTagNameMap`, `MathMLElementTagNameMap`)
2. **Converted to camelCase** via `CamelCase<S>`
3. **Mapped to a function** that accepts `(Attribute | Child)[]` arguments and returns the appropriate DOM element type.

### Supported Namespaces

| Namespace URI                          | Builder Property  | Element Map               |
| -------------------------------------- | ----------------- | ------------------------- |
| `"http://www.w3.org/1999/xhtml"`       | `$html`           | `HTMLElementTagNameMap`   |
| `"http://www.w3.org/2000/svg"`         | `$svg`            | `SVGElementTagNameMap`    |
| `"http://www.w3.org/1998/Math/MathML"` | `$mml`            | `MathMLElementTagNameMap` |
| any other string                       | `$dom(namespace)` | generic `Element`         |

**Example**

```ts
const div = $html.div({ class: "container" }, "Hello World");
const circle = $svg.circle({ cx: 50, cy: 50, r: 40, fill: "red" });

const customNS = $dom("http://schemas.example.com/custom");
const customElem = customNS.customElement({ "data-id": 123 }, "Custom Content");
```

---

## **`DomHelper` Interface**

The core **builder access API**, mixed into `Document` and `Window`.

### Methods

#### **`$dom(namespace)`**

Creates a namespace-specific DOM builder.

```ts
$dom<K extends keyof DomBuilders | string = string>(namespace: K): DomBuilders[K];
```

* **`namespace`**: XML namespace URI.
* **Returns**: Object with camelCase tag-name builder functions.

**Example**

```ts
const math = $dom("http://www.w3.org/1998/Math/MathML");
const equation = math.math({}, math.mi({}, "x"), math.mo({}, "+"), math.mi({}, "y"));
```

---

### Properties

| Property | Namespace | Description                  |
| -------- | --------- | ---------------------------- |
| `$html`  | XHTML     | Builders for HTML elements   |
| `$svg`   | SVG       | Builders for SVG elements    |
| `$mml`   | MathML    | Builders for MathML elements |

**Example**

```ts
const list = $html.ul({ class: "menu" },
  $html.li("Home"),
  $html.li("About"),
  $html.li("Contact")
);
```

---

## **Global Integration**

These helpers are **available globally**:

* **In `Document`**

```ts
document.$svg.circle({ r: 40, fill: "red" });
```

* **In `Window`**

```ts
$html.div({ class: "box" }, "Content");
```

* **As a standalone function**

```ts
const custom = $dom("http://schemas.example.com/custom");
custom.node({ "data-id": 42 }, "Example");
```

---

## **Argument Rules for Builder Functions**

Builder functions accept **any number of arguments** in **any order**:

* **Attributes object** (plain object of key-value pairs)
* **Child nodes** (strings, DOM nodes, observables, arrays of these)

**Example**

```ts
$html.div({ id: "main", class: "container" },
  "Some text",
  $html.span({ style: "color: red" }, "red text")
);
```

The builder merges all provided attributes and appends all children in sequence.

---

## **Advantages Over `document.createElement`**

* **Type-safe**: Returns correct element types (HTML/SVG/MathML)
* **Namespace-aware**: Handles XML namespaces automatically
* **CamelCase-friendly**: No need to write kebab-case in JS
* **Flexible arguments**: Mixed attributes and children
* **Global shortcuts**: `$html`, `$svg`, `$mml` available anywhere
