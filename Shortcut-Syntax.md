The HTML Builder's transformation capability is impressively automatic. It converts extended descriptive text into structured HTML with remarkable ease, requiring no supplementary configurations or external dependencies. This seamless process highlights the efficiency of the library, effortlessly translating text into functional HTML elements without any additional setup.

# Transforming HTML Builder Syntax

## 1. Creating a Set of Elements

### Original Syntax:

```javascript
$html(...)
```

### Transformed Syntax:

```javascript
new Html(...)
```

## 2. Getting an Element

### Original Syntax:

```javascript
$html[tagName]({}, ...)
```

### Transformed Syntax:

```javascript
new HtmlItem(tagName, {}, ...)
```

---
# Examples:

## Example 1: Creating a Set of HTML Elements

### Original Syntax:

```javascript
$html.div({ class: 'container' },
  $html.h1`Title`,
  $html.p`Paragraph`
)
```

### Transformed Syntax:

```javascript
new HtmlItem('div', { class: 'container' },
  new HtmlItem('h1', {}, 'Title'),
  new HtmlItem('p', {}, 'Paragraph')
)
```

## Example 2: Getting a Single HTML Element

### Original Syntax:

```javascript
$html.button({ type: 'submit' }, 'Submit')
```

### Transformed Syntax:

```javascript
new HtmlItem('button', { type: 'submit' }, 'Submit')
```

## Example 3: Nested Elements

### Original Syntax:

```javascript
$html.div(
  $html.span`Text`,
  $html.ul(
    $html.li`Item 1`,
    $html.li`Item 2`
  )
)
```

### Transformed Syntax:

```javascript
new HtmlItem('div', {},
  new HtmlItem('span', {}, 'Text'),
  new HtmlItem('ul', {},
    new HtmlItem('li', {}, 'Item 1'),
    new HtmlItem('li', {}, 'Item 2')
  )
)
```

## Example 4: Complex Structure

### Original Syntax:

```javascript
$html.section(
  $html.article(
    $html.h2`Title`,
    $html.p`Content`
  ),
  $html.aside(
    $html.h3`Sidebar`,
    $html.ul(
      $html.li`Item 1`,
      $html.li`Item 2`
    )
  )
)
```

### Transformed Syntax:

```javascript
new HtmlItem('section', {},
  new HtmlItem('article', {},
    new HtmlItem('h2', {}, 'Title'),
    new HtmlItem('p', {}, 'Content')
  ),
  new HtmlItem('aside', {},
    new HtmlItem('h3', {}, 'Sidebar'),
    new HtmlItem('ul', {},
      new HtmlItem('li', {}, 'Item 1'),
      new HtmlItem('li', {}, 'Item 2')
    )
  )
)
```

## Example 5: Custom Form

### Original Syntax:

```javascript
$html.form({ id: 'myForm', class: 'custom-form' },
  $html.label`Username`,
  $html.input({ type: 'text', id: 'username', name: 'username' }),
  $html.br(),
  $html.label`Email`,
  $html.input({ type: 'email', id: 'email', name: 'email' }),
  $html.br(),
  $html.label`Password`,
  $html.input({ type: 'password', id: 'password', name: 'password' }),
  $html.br(),
  $html.button({ type: 'submit' }, 'Submit')
)
```

### Transformed Syntax:

```javascript
new HtmlItem('form', { id: 'myForm', class: 'custom-form' },
  new HtmlItem('label', {}, 'Username'),
  new HtmlItem('input', { type: 'text', id: 'username', name: 'username' }),
  new HtmlItem('br', {}),
  new HtmlItem('label', {}, 'Email'),
  new HtmlItem('input', { type: 'email', id: 'email', name: 'email' }),
  new HtmlItem('br', {}),
  new HtmlItem('label', {}, 'Password'),
  new HtmlItem('input', { type: 'password', id: 'password', name: 'password' }),
  new HtmlItem('br', {}),
  new HtmlItem('button', { type: 'submit' }, 'Submit')
)
```

## Example 6: Dynamic List

### Original Syntax:

```javascript
$html.ul(
  $html.li`Item 1`,
  $html.li`Item 2`,
  $html.li`Item 3`
)
```

### Transformed Syntax:

```javascript
new HtmlItem('ul', {},
  new HtmlItem('li', {}, 'Item 1'),
  new HtmlItem('li', {}, 'Item 2'),
  new HtmlItem('li', {}, 'Item 3')
)
```

## Example 7: Heading with Links

### Original Syntax:

```javascript
$html.section(
  $html.h2`Main Heading`,
  $html.nav(
    $html.a({ href: '#home' }, 'Home'),
    $html.a({ href: '#about' }, 'About'),
    $html.a({ href: '#contact' }, 'Contact')
  )
)
```

### Transformed Syntax:

```javascript
new HtmlItem('section', {},
  new HtmlItem('h2', {}, 'Main Heading'),
  new HtmlItem('nav', {},
    new HtmlItem('a', { href: '#home' }, 'Home'),
    new HtmlItem('a', { href: '#about' }, 'About'),
    new HtmlItem('a', { href: '#contact' }, 'Contact')
  )
)
```