# `Html` Class:

- **Purpose**: Helps build collections of HTML elements.

## Methods:

1. **Constructor**
   - **Parameters**:
     - `...elements` (...any): HTML elements, strings, or anything else to include in the collection.
   - **Example**:
     ```javascript
     const htmlCollection = new Html(element1, element2, element3);
     ```

2. **`build()` Method**
   - **Returns**: DocumentFragment - The constructed document fragment.
   - **Example**:
     ```javascript
     const fragment = htmlCollection.build();
     ```

---
# `HtmlAttributes` Class:

- **Purpose**: Manages HTML element attributes.

## Methods:

1. **Constructor**
   - **Parameters**:
     - `attributes` (Object): The attributes to apply.
   - **Example**:
     ```javascript
     const attributes = new HtmlAttributes({ class: 'container', id: 'myId' });
     ```
  
2. **`build(element)` Method**
   - **Parameters**:
     - `element` (HTMLElement): The HTML element to apply attributes to.
   - **Returns**: HTMLElement - The modified HTML element.
   - **Example**:
     ```javascript
     const modifiedElement = attributes.build(myElement);
     ```

---
# `HtmlItem` Class:

- **Purpose**: Represents an HTML element.

## Methods:

1. **Constructor**
   - **Parameters**:
     - `tagName` (string): The tag name of the HTML element.
     - `attributes` (Object|HtmlAttributes): The attributes of the HTML element.
     - `children` (...(string|HtmlItem)): Child elements or text content.
   - **Example**:
     ```javascript
     const element = new HtmlItem('div', { class: 'container' }, 'Content');
     ```
   - **Shortcut**: [See more](#factory-functions-shortcut-methods)
  
2. **`build()` Method**
   - **Returns**: HTMLElement - The constructed HTML element.
   - **Example**:
     ```javascript
     const divElement = element.build();
     ```

---
# Factory Functions (Shortcut Methods):

## `$html.tagName(...)`

- **Purpose**: Shortcut method for creating specific HTML elements.
- Use `$html.tagName(...)` instead of `new HtmlItem(tagName, ...)`
- Any capital letters in `tagName` will transform to small letters and prepend hyphen. Examples:-
  - `$html.codeWindow(...)` &rarr; `<code-window>`
  - `$html.codeBlock(...)` &rarr; `<code-block>`
  - `$html.codeBlockWindow(...)` &rarr; `<code-block-window>`
- If you don't need any attributes, then use
  ```javascript
  const paragraph = $html.p`This is a paragraph.`;
  ```
  or
  ```javascript
  const paragraph = $html.p('This is a paragraph.');
  ```
  instead of
  ```javascript
  const paragraph = $html.p({}, 'This is a paragraph.');
  ```

> [!NOTE]
> The `Without attribute` feature only works in factory functions (shortcut methods). It doesn't work in the `HtmlItem` constructor.
  
### Usage:

```javascript
const paragraph = $html.p({}, 'This is a paragraph.');
const heading = $html.h1({}, 'This is a heading.');
```
Or, without `{}`
```javascript
const paragraph = $html.p`This is a paragraph.`;
const heading = $html.h1`This is a heading.`;
```

### Example Usage:

```javascript
// Create HTML elements using factory functions
const paragraph = $html.p`This is a paragraph.`;
const heading = $html.h1`This is a heading.`;

// Build and append the elements
document.body.appendChild(paragraph.build());
document.body.appendChild(heading.build());
```

## `$html(...)`

- **Purpose**: Shortcut method for creating a set of HTML elements.

## To learn more about shortcut syntax, visit the [Shortcut Syntax Page](link-to-your-shortcut-syntax-page).