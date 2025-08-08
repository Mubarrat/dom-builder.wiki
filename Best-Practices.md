# **Best Practices – DOM Builder & Reactivity Library**

This guide outlines recommended usage patterns for building reactive UIs with `baseObservable`, `observable`, `arrayObservable`, computed observables, and DOM builder functions.

---

## **1. Understanding the Core Reactive Primitives**

### 1.1 `baseObservable`

* **Purpose:** The low-level building block for observables.
* **Accepts:** Only a **function** to define how to get the value.
* **Usage:**

  * Intended for internal use or creating custom derived observables.
  * Avoid direct use in app code.

```ts
function customObservable(getterFn) {
	const base = baseObservable(getterFn);
	// Extend logic here
	return base;
}
```

---

### 1.2 `observable`

* **Purpose:** Holds a single reactive value.
* **Accepts:** Any type of initial value.
* **Usage:** Use for scalars, objects, or non-array data.

```ts
const count = observable(0);

// Callable syntax
count(count() + 1);

// `.value` syntax (recommended for readability)
count.value++;
```

*💡 Best Practice:* Prefer `.value` for simple mutations; callable form suits functional updates.

---

### 1.3 `arrayObservable`

* **Purpose:** Reactive array with fine-grained mutation events.
* **Accepts:**

  * Iterable (Set, Map.keys(), etc.)
  * Array-like objects
  * Numbers (to create empty arrays of fixed length)
* **Usage:** Use for any array where mutation events matter.

```ts
const items = arrayObservable([1, 2, 3]);
items.push(4);       // Notifies subscribers
items.splice(1, 1);  // Notifies with removed items
```

---

## **2. Computed Observables**

### 2.1 `fn.computed`

* **Purpose:** Create reactive derived values from observables.
* **Behavior:** Recomputes on any dependent observable change.

```ts
const a = observable(2);
const b = observable(3);
const sum = (() => a() + b()).computed(a, b);

console.log(sum()); // 5
a(5);
console.log(sum()); // 8
```

*💡 Best Practice:* Keep computed functions pure — only read observables and return derived results.

---

### 2.2 `cstr` (Computed String Template)

* **Purpose:** Build reactive strings with embedded observables.
* **Example:**

```ts
const name = observable('Alice');
const age = observable(30);

const greeting = cstr`Hello, ${name}! Age: ${age}`;
console.log(greeting()); // "Hello, Alice! Age: 30"

name('Bob'); // Updates greeting automatically
```

*💡 Best Practice:* Use `cstr` for auto-updating reactive strings.

---

## **3. DOM Builder Functions**

### 3.1 `$dom(namespace)`

* **Purpose:** Create builder functions for an XML namespace.

```ts
const custom = $dom("http://schemas.example.com/custom");
const elem = custom.myElement({ "data-id": 1 }, "Content");
```

---

### 3.2 `$html`, `$svg`, `$mml`

* **Purpose:** Shortcut builders for HTML, SVG, and MathML.

```ts
const div = $html.div({ class: "box" }, "Hello");
const circle = $svg.circle({ cx: 50, cy: 50, r: 25 });
const math = $mml.math($mml.mi("x"), $mml.mo("+"), $mml.mi("y"));
```

---

### 3.3 Mixing DOM Builders and Observables

* Children can be strings, DOM nodes, observables, or arrays of those.
* Reactive example:

```ts
const count = observable(0);

document.body.appendChild(
	$html.div("Count: ", count)
);

setInterval(() => count.value++, 1000);
```

*💡 Best Practice:* Pass observables directly to builders to enable automatic updates.

---

## **4. General Recommendations**

* Use `observable` for single values; `arrayObservable` for arrays.
* Use `.value` or callable forms based on readability — both trigger reactivity identically.
* Keep computed functions pure.
* Use DOM builders for cleaner, declarative element creation.
* Pass observables directly to DOM builders for automatic reactive updates.

---

## **5. Common Anti-Patterns and Pitfalls**

Avoid these for cleaner and more efficient reactive code.

---

### 5.1 Using `observable` for Arrays Instead of `arrayObservable`

```ts
// ❌ Bad
const list = observable([1, 2, 3]);
list.value.push(4); // No fine-grained mutation notification

// ✅ Good
const list = arrayObservable([1, 2, 3]);
list.push(4); // Notifies subscribers properly
```

---

### 5.2 Mutating Nested Objects Without Notification

```ts
// ❌ Bad
const user = observable({ name: "Alice", age: 30 });
user().age = 31; // No notification triggered

// ✅ Good
user({ ...user(), age: 31 }); // Triggers notification

// Or manually notify:
user().age = 31;
user.notify();
```

---

### 5.3 Over-Nesting Computed Observables

```ts
// ❌ Bad
const a = observable(1);
const b = () => a() * 2;
const c = () => b() + 3;
const d = c.computed(b.computed(a));

// ✅ Good
const a = observable(1);
const c = () => a() * 2 + 3;
const d = c.computed(a);
```

---

### 5.4 Wrapping Static Values in Observables

```ts
// ❌ Bad
const title = observable("My App Title");

// ✅ Good
const title = "My App Title";
```

---

### 5.5 Excessive Use of Function Calls Over `.value`

```ts
// ❌ Bad
count(count() + 1);

// ✅ Good
count.value++;
```
