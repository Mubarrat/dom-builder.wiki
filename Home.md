# Dom-Builder

> **Looking for HTML Builder?**
> The project was renamed to **Dom-Builder** starting from version **3.0.0** for clarity.
> If you want to continue using the older `html-builder`, use versions **less than 3.0.0**.

---

## Overview

**Dom-Builder** is a modern JavaScript library designed for declarative construction and updating of DOM elements with simplicity and precision.

It is an evolution of [`html-builder`](https://github.com/Mubarrat/html-builder), improving the API for better clarity, adopting an MVVM-friendly architecture, and providing a cleaner developer experience.

---

## What’s New in Dom-Builder (v3+)

* The library is **renamed to Dom-Builder** to emphasize its focus on DOM manipulation.
* Removed the old `build()` pattern — now declarative usage is default and simpler.
* Added optional MVVM utilities such as `observable`, `computed`, and `reupdate` to enhance state management.
* Removed verbose `new HtmlItem(...)` syntax, replaced with a concise, fluent `$html.div(...)` style API.
* Smaller, faster, and completely framework-agnostic.

---

## Getting Started

**Dom-Builder** is primarily browser-focused and intended to be used via direct `<script>` tags.

### Installation

* Download the latest release from the [Releases page](https://github.com/Mubarrat/dom-builder/releases).
* Or include via CDN:

```html
<script src="https://cdn.jsdelivr.net/gh/Mubarrat/dom-builder@3.x/dist/dom.min.js"></script>
```

---

## Migration from HTML Builder

* `dom-builder` is a continuation of `html-builder` starting from version `3.0.0`.
* No major breaking changes, but some API simplifications.
* The old `build()` method is no longer needed.
* The long-form `new HtmlItem(...)` syntax has been removed — use the new concise `$html` syntax.
* MVVM-style utilities are newly introduced to improve state handling.

For more, see the [Migration Guide](Migration-from-html-builder).

---

## Documentation and Resources

* [API Documentation](API-Documentation)
* [Examples](Examples)
* [Best Practices](Best-Practices)
* [Migration from HTML Builder](Migration-from-html-builder)
* [MVVM Patterns](MVVM-Patterns)

---

## License

Dom-Builder is released under the [MIT License](https://github.com/Mubarrat/dom-builder/LICENSE.md).
