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