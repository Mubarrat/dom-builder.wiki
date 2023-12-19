Let's assume you have a simple HTML structure you want to create programmatically using the HTML builder library.

# 1. Example
This example demonstrates how to use the HTML builder library to create HTML elements (in this case, a `<div>` with `<h1>` and `<p>` children) and add them to the web page.
```javascript
// Creating a div with some attributes and children
const myDivElement = $html.div({ class: "container", id: "myContainer" },
  $html.h1("Hello, World!"),
  $html.p("This is a paragraph inside the div.")
).build();

// Appending the created div to the body of the document when the window loads.
window.onload = () => document.body.appendChild(myDivElement);
```
## Explanation:
1. Creating a Div Element:
   * `const myDivElement = $html.div(...)` creates a `<div>` element using the library.
   * Attributes like `class` and `id` are added to the `<div>`
2. Adding Child Elements:
   * `$html.h1("Hello, World!")` creates an `<h1>` element as a child of the `<div>`.
   * `$html.p("This is a paragraph inside the div.")` creates a `<p>` element as another child of the `<div>`.
3. Building the HTML Elements:
   * `.build()` method is called to construct the entire structure.
4. Appending to the Document:
   * `document.body.appendChild(myDivElement)` appends the constructed HTML structure to the body of the HTML document.

---
# 2. Example
This example showcases how the HTML builder library can create a set of specified HTML elements and append it to the webpage. This method can be beneficial for efficiency when adding multiple elements to the DOM at once, as it allows you to make a single append operation rather than appending each element individually.

```javascript
// Creating a set of HTML elements
const elementSet = $html(
  $html.h1("Hello, World!"),
  $html.p("This is a paragraph inside the div.")
).build();

// Appending the set to the body of the document when the window loads.
window.onload = () => document.body.appendChild(elementSet);
```

## Explanation
1. Creating a set of elements:
   * `const elementSet = $html(...)` constructs a set of elements containing `<h1>` and a `<p>` element using the HTML builder library.
2. Building the HTML Elements:
   * `.build()` method is called to construct the set of elements.
3. Appending to the Document:
   * `document.body.appendChild(elementSet)` adds the constructed document fragment (containing the elements) to the body of the HTML document.

---
# 3. Example

This example demonstrates how you can use the HTML builder library to create a `<div>` element with specific styles, an event listener, and custom data attributes. Adjust the attributes and their values according to your requirements.

```javascript
// Create an HTML element with styles, event listener, and data attributes
const styledDiv = $html.div(
  {
    class: 'container',
    style: {
      backgroundColor: 'lightblue',
      padding: '20px',
      color: 'white',
      borderRadius: '8px'
    },
    on: {
      click() {
        alert('Clicked!');
      },
      mouseover() {
        alert('You touched me.');
      }
      /*
      Or,
      click: () => {
        alert('Clicked!');
      }
      You can also use array of functions or nested array and functions.
      It doesn't matter. It recursively appended when run. Like:-
      click: [
        () => { alert('Clicked 1!') },
        () => { alert('Clicked 2!') },
        [
          () => { alert('Clicked 3!') },
          [
            () => { alert('Clicked 4!') },
            ...
          ]
        ]
      ]
      It will be run as:-
      click() {
        (() => { alert('Clicked 1!') })();
        (() => { alert('Clicked 2!') })();
        (() => { alert('Clicked 3!') })();
        (() => { alert('Clicked 4!') })();
        ...
      }
      */
    },
    /*
    You can also individually add outside of on. Example:
    onclick() { ... },
    onmouseover() { ... }
    */
    data: {
      id: 123,
      user: {
        name: 'John Doe',
        email: 'john@example.com'
      }
    }
    /*
    You can also individually add data. Example:
    "data-id": 123,
    "data-user": {
      name: 'John Doe',
      email: 'john@example.com'
    }
    */
  },
  'Styled Div - Click me!'
);

// Build the element
const divElement = styledDiv.build();

// Append the element to the body when the window loads.
window.onload = () => document.body.appendChild(divElement);
```

## Explanation:

- `class`: Adds a CSS class to the `<div>` element.
- `style`: Applies inline CSS styles to the `<div>` element.
- `on`: Attaches an event listener (in this case, a click and mouseover event) to the `<div>` element.
- `data`: Sets custom data attributes (`id` and `user`) to the `<div>` element.

---
# 4. Example

This example showcases a complex structure built using the HTML builder library. It creates a `<div>` element with nested child elements, including a header (`<h2>`), a paragraph (`<p>`), an unordered list (`<ul>`), and multiple list items (`<li>`).

```javascript
// Creating a complex structure with nested elements
const complexElement = $html.div({ class: 'complex-container' },
  $html.h2('Complex Element'),
  $html.p('This is a complex element with nested structure.'),
  $html.ul({ class: 'list' },
    $html.li('Item 1'),
    $html.li('Item 2'),
    $html.li('Item 3')
  )
).build();

// Appending the complex structure to the body when the window loads.
window.onload = () => document.body.appendChild(complexElement);
```

## Explanation:

- `class`: Adds a CSS class to the top-level `<div>` element.
- `h2`: Creates a heading within the `<div>`.
- `p`: Inserts a paragraph within the `<div>`.
- `ul`: Creates an unordered list with a specified CSS class.
- `li`: Adds list items within the unordered list.

This demonstrates the creation of a more intricate HTML structure using nested elements.

---
# 5. Example

This example showcases the creation of a form using the HTML builder library. It illustrates how to generate a form element with various input fields and handling the form submission event.

```javascript
// Create a form with input fields and handle submission
const form = $html.form(
  {
    id: 'myForm',
    class: 'custom-form',
    // Handling form submission
    onsubmit(event) {
      event.preventDefault();
      // Handle form submission logic here
    }
  },
  /*
  Use an array here for flat mapping (flatmap(...) if you're returning an
  array or use map(...)) rather than writing as an individual). Or you can
  also use map(...) everywhere. It doesn't matter but it's recommended.
  */
  ...['Username', 'Email', 'Password'].flatMap(x => [
    $html.label({ for: x.toLowerCase() }, x),
    $html.input({
      type: x === 'Username' ? 'text' : x.toLowerCase(),
      id: x.toLowerCase(),
      name: x.toLowerCase()
    }),
    $html.br()
  ]),
  $html.button({ type: 'submit' }, 'Submit')
).build();

// Append the form to the body when the window loads.
window.onload = () => document.body.appendChild(form);
```

## Explanation:

- `id`: Assigns an identifier to the form for targeting in CSS or JavaScript.
- `class`: Adds a specific class to style the form using CSS.
- `onsubmit`: Defines a submission event handler to prevent the default form submission behavior and implement custom logic.
- Input Fields:
  - Username: Accepts text input.
  - Email: Accepts email input.
  - Password: Accepts password input.
- `button`: Generates a submit button to trigger the form submission.

When the window loads, the created form is appended to the body of the HTML document, ready for user interaction.

# Wants More code sample and examples.