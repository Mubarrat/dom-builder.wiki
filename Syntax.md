The HTML Builder's transformation process is remarkably automatic. It effortlessly translates concise text descriptions into complex HTML structures, showcasing the library's efficiency. This seamless transformation occurs without any additional configurations or external dependencies, emphasizing the library's ability to swiftly convert text into fully functional HTML elements.

# Transforming HTML Builder Syntax

## 1. Creating a Set of Elements

### Shortcut Syntax:

```javascript
$html(...)
```

### Long Syntax:

```javascript
new Html(...)
```

## 2. Getting an Element

### Shortcut Syntax:

```javascript
$html[tagName]({}, ...)
```

### Long Syntax:

```javascript
new HtmlItem(tagName, {}, ...)
```

---
# Examples:

Most special section, See our 105 examples of using our Html Builder library.

## Example 1: Creating a Set of HTML Elements

### Shortcut Syntax:

```javascript
$html.div({ class: 'container' },
  $html.h1`Title`,
  $html.p`Paragraph`
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'container' },
  new HtmlItem('h1', {}, 'Title'),
  new HtmlItem('p', {}, 'Paragraph')
)
```

## Example 2: Getting a Single HTML Element

### Shortcut Syntax:

```javascript
$html.button({ type: 'submit' }, 'Submit')
```

### Long Syntax:

```javascript
new HtmlItem('button', { type: 'submit' }, 'Submit')
```

## Example 3: Nested Elements

### Shortcut Syntax:

```javascript
$html.div(
  $html.span`Text`,
  $html.ul(
    $html.li`Item 1`,
    $html.li`Item 2`
  )
)
```

### Long Syntax:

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

### Shortcut Syntax:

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

### Long Syntax:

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

### Shortcut Syntax:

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

### Long Syntax:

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

## Example 6: Unordered List

### Shortcut Syntax:

```javascript
$html.ul(
  $html.li`Item 1`,
  $html.li`Item 2`,
  $html.li`Item 3`
)
```

### Long Syntax:

```javascript
new HtmlItem('ul', {},
  new HtmlItem('li', {}, 'Item 1'),
  new HtmlItem('li', {}, 'Item 2'),
  new HtmlItem('li', {}, 'Item 3')
)
```

## Example 7: Heading with Links

### Shortcut Syntax:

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

### Long Syntax:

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

## Example 8: Table Structure

### Shortcut Syntax:

```javascript
$html.table(
  $html.thead(
    $html.tr(
      $html.th`Name`,
      $html.th`Age`
    )
  ),
  $html.tbody(
    $html.tr(
      $html.td`John Doe`,
      $html.td`30`
    ),
    $html.tr(
      $html.td`Jane Smith`,
      $html.td`25`
    )
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('table', {},
  new HtmlItem('thead', {},
    new HtmlItem('tr', {},
      new HtmlItem('th', {}, 'Name'),
      new HtmlItem('th', {}, 'Age')
    )
  ),
  new HtmlItem('tbody', {},
    new HtmlItem('tr', {},
      new HtmlItem('td', {}, 'John Doe'),
      new HtmlItem('td', {}, '30')
    ),
    new HtmlItem('tr', {},
      new HtmlItem('td', {}, 'Jane Smith'),
      new HtmlItem('td', {}, '25')
    )
  )
)
```

## Example 9: Ordered List

### Shortcut Syntax:

```javascript
$html.ol(
  $html.li`Item 1`,
  $html.li`Item 2`,
  $html.li`Item 3`
)
```

### Long Syntax:

```javascript
new HtmlItem('ol', {},
  new HtmlItem('li', {}, 'Item 1'),
  new HtmlItem('li', {}, 'Item 2'),
  new HtmlItem('li', {}, 'Item 3')
)
```

## Example 10: Formatted Text

### Shortcut Syntax:

```javascript
$html.span({ style: { fontWeight: 'bold', color: 'blue' } }, 'Important Text')
```

### Long Syntax:

```javascript
new HtmlItem('span', { style: { fontWeight: 'bold', color: 'blue' } }, 'Important Text')
```

## Example 11: Image Embed

### Shortcut Syntax:

```javascript
$html.img({ src: 'path/to/image.jpg', alt: 'Image' })
```

### Long Syntax:

```javascript
new HtmlItem('img', { src: 'path/to/image.jpg', alt: 'Image' })
```

## Example 12: Link List

### Shortcut Syntax:

```javascript
$html.nav(
  $html.a({ href: '#home' }, 'Home'),
  $html.a({ href: '#about' }, 'About'),
  $html.a({ href: '#contact' }, 'Contact')
)
```

### Long Syntax:

```javascript
new HtmlItem('nav', {},
  new HtmlItem('a', { href: '#home' }, 'Home'),
  new HtmlItem('a', { href: '#about' }, 'About'),
  new HtmlItem('a', { href: '#contact' }, 'Contact')
)
```

## Example 13: Embedding Videos

### Shortcut Syntax:

```javascript
$html.video({ src: 'path/to/video.mp4', controls: true })
```

### Long Syntax:

```javascript
new HtmlItem('video', { src: 'path/to/video.mp4', controls: true })
```

## Example 14: Formatted Text with Line Break

### Shortcut Syntax:

```javascript
$html.div(
  $html.p`First paragraph`,
  $html.br(),
  $html.p`Second paragraph`
)
```

### Long Syntax:

```javascript
new HtmlItem('div', {},
  new HtmlItem('p', {}, 'First paragraph'),
  new HtmlItem('br', {}),
  new HtmlItem('p', {}, 'Second paragraph')
)
```

## Example 15: Horizontal Rule and Dividing Content

### Shortcut Syntax:

```javascript
$html.section(
  $html.h2`Section Title`,
  $html.hr(),
  $html.p`Section content`
)
```

### Long Syntax:

```javascript
new HtmlItem('section', {},
  new HtmlItem('h2', {}, 'Section Title'),
  new HtmlItem('hr', {}),
  new HtmlItem('p', {}, 'Section content')
)
```

## Example 16: Creating a Definition List

### Shortcut Syntax:

```javascript
$html.dl(
  $html.dt`Term 1`,
  $html.dd`Description 1`,
  $html.dt`Term 2`,
  $html.dd`Description 2`
)
```

### Long Syntax:

```javascript
new HtmlItem('dl', {},
  new HtmlItem('dt', {}, 'Term 1'),
  new HtmlItem('dd', {}, 'Description 1'),
  new HtmlItem('dt', {}, 'Term 2'),
  new HtmlItem('dd', {}, 'Description 2')
)
```

## Example 17: Creating an Abbreviation List

### Shortcut Syntax:

```javascript
$html.abbr({ title: 'Hypertext Markup Language' }, 'HTML'),
$html.abbr({ title: 'Cascading Style Sheets' }, 'CSS'),
$html.abbr({ title: 'JavaScript' }, 'JS'),
```

### Long Syntax:

```javascript
new HtmlItem('abbr', { title: 'Hypertext Markup Language' }, 'HTML'),
new HtmlItem('abbr', { title: 'Cascading Style Sheets' }, 'CSS'),
new HtmlItem('abbr', { title: 'JavaScript' }, 'JS'),
```

## Example 18: Creating a Code Block

### Shortcut Syntax:

```javascript
$html.pre(
  $html.code(`console.log('Hello, world!');`)
)
```

### Long Syntax:

```javascript
new HtmlItem('pre', {},
  new HtmlItem('code', {}, `console.log('Hello, world!');`)
)
```

## Example 19: Creating a Set of Tables

### Shortcut Syntax:

```javascript
$html.table(
  $html.thead(
    $html.tr(
      $html.th`Name`,
      $html.th`Age`
    )
  ),
  $html.tbody(
    $html.tr(
      $html.td`John`,
      $html.td`25`
    ),
    $html.tr(
      $html.td`Alice`,
      $html.td`30`
    )
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('table', {},
  new HtmlItem('thead', {},
    new HtmlItem('tr', {},
      new HtmlItem('th', {}, 'Name'),
      new HtmlItem('th', {}, 'Age')
    )
  ),
  new HtmlItem('tbody', {},
    new HtmlItem('tr', {},
      new HtmlItem('td', {}, 'John'),
      new HtmlItem('td', {}, '25')
    ),
    new HtmlItem('tr', {},
      new HtmlItem('td', {}, 'Alice'),
      new HtmlItem('td', {}, '30')
    )
  )
)
```

## Example 20: Creating a Set of Definition Terms

### Shortcut Syntax:

```javascript
$html.dl(
  $html.dt`HTML`,
  $html.dd`Hypertext Markup Language`,
  $html.dt`CSS`,
  $html.dd`Cascading Style Sheets`
)
```

### Long Syntax:

```javascript
new HtmlItem('dl', {},
  new HtmlItem('dt', {}, 'HTML'),
  new HtmlItem('dd', {}, 'Hypertext Markup Language'),
  new HtmlItem('dt', {}, 'CSS'),
  new HtmlItem('dd', {}, 'Cascading Style Sheets')
)
```

## Example 21: Creating an Audio Element

### Shortcut Syntax:

```javascript
$html.audio({ src: 'path/to/audio.mp3', controls: true })
```

### Long Syntax:

```javascript
new HtmlItem('audio', { src: 'path/to/audio.mp3', controls: true })
```

## Example 22: Creating an Address Block

### Shortcut Syntax:

```javascript
$html.address(
  $html.p`123 Example Street`,
  $html.p`City, Country`
)
```

### Long Syntax:

```javascript
new HtmlItem('address', {},
  new HtmlItem('p', {}, '123 Example Street'),
  new HtmlItem('p', {}, 'City, Country')
)
```

## Example 23: Creating a Select Element with Options

### Shortcut Syntax:

```javascript
$html.select(
  $html.option({ value: 'apple' }, 'Apple'),
  $html.option({ value: 'orange' }, 'Orange'),
  $html.option({ value: 'banana' }, 'Banana')
)
```

### Long Syntax:

```javascript
new HtmlItem('select', {},
  new HtmlItem('option', { value: 'apple' }, 'Apple'),
  new HtmlItem('option', { value: 'orange' }, 'Orange'),
  new HtmlItem('option', { value: 'banana' }, 'Banana')
)
```

## Example 24: Creating a Figure Element

### Shortcut Syntax:

```javascript
$html.figure(
  $html.img({ src: 'path/to/image.jpg', alt: 'Image Description' }),
  $html.figcaption`Image Caption`
)
```

### Long Syntax:

```javascript
new HtmlItem('figure', {},
  new HtmlItem('img', { src: 'path/to/image.jpg', alt: 'Image Description' }),
  new HtmlItem('figcaption', {}, 'Image Caption')
)
```

## Example 25: Creating an Ordered List with Nested Lists

### Shortcut Syntax:

```javascript
$html.ol(
  $html.li`Item 1`,
  $html.li`Item 2`,
  $html.li(
    $html.ul(
      $html.li`Nested Item 1`,
      $html.li`Nested Item 2`
    )
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('ol', {},
  new HtmlItem('li', {}, 'Item 1'),
  new HtmlItem('li', {}, 'Item 2'),
  new HtmlItem('li', {},
    new HtmlItem('ul', {},
      new HtmlItem('li', {}, 'Nested Item 1'),
      new HtmlItem('li', {}, 'Nested Item 2')
    )
  )
)
```

## Example 26: Creating a Range Input Element

### Shortcut Syntax:

```javascript
$html.input({ type: 'range', min: 0, max: 100, value: 50 })
```

### Long Syntax:

```javascript
new HtmlItem('input', { type: 'range', min: 0, max: 100, value: 50 })
```

## Example 27: Creating a Progress Element

### Shortcut Syntax:

```javascript
$html.progress({ value: 60, max: 100 })
```

### Long Syntax:

```javascript
new HtmlItem('progress', { value: 60, max: 100 })
```

## Example 28: Creating a Math Element

### Shortcut Syntax:

```javascript
$html.math(
  $html.mrow(
    $html.mn`2`,
    $html.mo`+`,
    $html.mn`2`,
    $html.mo`=`,
    $html.mn`4`
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('math', {},
  new HtmlItem('mrow', {},
    new HtmlItem('mn', {}, '2'),
    new HtmlItem('mo', {}, '+'),
    new HtmlItem('mn', {}, '2'),
    new HtmlItem('mo', {}, '='),
    new HtmlItem('mn', {}, '4')
  )
)
```

## Example 29: Creating a Blockquote Element with a Citation

### Shortcut Syntax:

```javascript
$html.blockquote(
  $html.p`This is a quoted text.`,
  $html.footer`- Author`
)
```

### Long Syntax:

```javascript
new HtmlItem('blockquote', {},
  new HtmlItem('p', {}, 'This is a quoted text.'),
  new HtmlItem('footer', {}, '- Author')
)
```

## Example 30: Creating a Video Element

### Shortcut Syntax:

```javascript
$html.video({ src: 'path/to/video.mp4', controls: true })
```

### Long Syntax:

```javascript
new HtmlItem('video', { src: 'path/to/video.mp4', controls: true })
```

## Example 31: Creating a Details Element with Summary

### Shortcut Syntax:

```javascript
$html.details(
  $html.summary`Click to expand`,
  $html.p`Hidden content here.`
)
```

### Long Syntax:

```javascript
new HtmlItem('details', {},
  new HtmlItem('summary', {}, 'Click to expand'),
  new HtmlItem('p', {}, 'Hidden content here.')
)
```

## Example 32: Creating a Table Element with Rows and Cells

### Shortcut Syntax:

```javascript
$html.table(
  $html.tr(
    $html.th`Name`,
    $html.th`Age`
  ),
  $html.tr(
    $html.td`John`,
    $html.td`30`
  ),
  $html.tr(
    $html.td`Alice`,
    $html.td`25`
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('table', {},
  new HtmlItem('tr', {},
    new HtmlItem('th', {}, 'Name'),
    new HtmlItem('th', {}, 'Age')
  ),
  new HtmlItem('tr', {},
    new HtmlItem('td', {}, 'John'),
    new HtmlItem('td', {}, '30')
  ),
  new HtmlItem('tr', {},
    new HtmlItem('td', {}, 'Alice'),
    new HtmlItem('td', {}, '25')
  )
)
```

## Example 33: Creating a Form with Radio Buttons

### Shortcut Syntax:

```javascript
$html.form(
  $html.label`Option 1`,
  $html.input({ type: 'radio', name: 'option', value: '1' }),
  $html.br(),
  $html.label`Option 2`,
  $html.input({ type: 'radio', name: 'option', value: '2' }),
  $html.br(),
  $html.label`Option 3`,
  $html.input({ type: 'radio', name: 'option', value: '3' })
)
```

### Long Syntax:

```javascript
new HtmlItem('form', {},
  new HtmlItem('label', {}, 'Option 1'),
  new HtmlItem('input', { type: 'radio', name: 'option', value: '1' }),
  new HtmlItem('br', {}),
  new HtmlItem('label', {}, 'Option 2'),
  new HtmlItem('input', { type: 'radio', name: 'option', value: '2' }),
  new HtmlItem('br', {}),
  new HtmlItem('label', {}, 'Option 3'),
  new HtmlItem('input', { type: 'radio', name: 'option', value: '3' })
)
```

## Example 34: Creating a Range Input Element

### Shortcut Syntax:

```javascript
$html.input({ type: 'range', min: '0', max: '100', value: '50' })
```

### Long Syntax:

```javascript
new HtmlItem('input', { type: 'range', min: '0', max: '100', value: '50' })
```

## Example 35: Creating a Figure with Image and Caption

### Shortcut Syntax:

```javascript
$html.figure(
  $html.img({ src: 'path/to/image.jpg', alt: 'Image' }),
  $html.figcaption`Image Caption`
)
```

### Long Syntax:

```javascript
new HtmlItem('figure', {},
  new HtmlItem('img', { src: 'path/to/image.jpg', alt: 'Image' }),
  new HtmlItem('figcaption', {}, 'Image Caption')
)
```

## Example 36: Creating a Datalist Element with Options

### Shortcut Syntax:

```javascript
$html.datalist(
  $html.option({ value: 'Option 1' }),
  $html.option({ value: 'Option 2' }),
  $html.option({ value: 'Option 3' })
)
```

### Long Syntax:

```javascript
new HtmlItem('datalist', {},
  new HtmlItem('option', { value: 'Option 1' }),
  new HtmlItem('option', { value: 'Option 2' }),
  new HtmlItem('option', { value: 'Option 3' })
)
```

## Example 37: Creating an Ordered List with Nested Lists

### Shortcut Syntax:

```javascript
$html.ol(
  $html.li`Item 1`,
  $html.li(
    $html.span`Item 2`,
    $html.ul(
      $html.li`Nested Item 1`,
      $html.li`Nested Item 2`
    )
  ),
  $html.li`Item 3`
)
```

### Long Syntax:

```javascript
new HtmlItem('ol', {},
  new HtmlItem('li', {}, 'Item 1'),
  new HtmlItem('li', {},
    new HtmlItem('span', {}, 'Item 2'),
    new HtmlItem('ul', {},
      new HtmlItem('li', {}, 'Nested Item 1'),
      new HtmlItem('li', {}, 'Nested Item 2')
    )
  ),
  new HtmlItem('li', {}, 'Item 3')
)
```

## Example 38: Creating a Preformatted Text Block

### Shortcut Syntax:

```javascript
$html.pre`const x = 5;
console.log(x);`
```

### Long Syntax:

```javascript
new HtmlItem('pre', {}, `const x = 5;
console.log(x);`)
```

## Example 39: Creating a Time Element with Date and Time

### Shortcut Syntax:

```javascript
$html.time({ datetime: '2023-12-31T12:00:00Z' }, 'December 31, 2023, 12:00 PM')
```

### Long Syntax:

```javascript
new HtmlItem('time', { datetime: '2023-12-31T12:00:00Z' }, 'December 31, 2023, 12:00 PM')
```

## Example 40: Creating a Footer with Copyright

### Shortcut Syntax:

```javascript
$html.footer(
  $html.p`© 2023 MyWebsite. All rights reserved.`
)
```

### Long Syntax:

```javascript
new HtmlItem('footer', {},
  new HtmlItem('p', {}, '© 2023 MyWebsite. All rights reserved.')
)
```

## Example 41: Creating a Range Input Element

### Shortcut Syntax:

```javascript
$html.input({ type: 'range', min: '0', max: '100', value: '50' })
```

### Long Syntax:

```javascript
new HtmlItem('input', { type: 'range', min: '0', max: '100', value: '50' })
```

## Example 42: Creating a Main Element with Sections

### Shortcut Syntax:

```javascript
$html.main(
  $html.section(
    $html.h2`Section 1`,
    $html.p`Content for Section 1`
  ),
  $html.section(
    $html.h2`Section 2`,
    $html.p`Content for Section 2`
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('main', {},
  new HtmlItem('section', {},
    new HtmlItem('h2', {}, 'Section 1'),
    new HtmlItem('p', {}, 'Content for Section 1')
  ),
  new HtmlItem('section', {},
    new HtmlItem('h2', {}, 'Section 2'),
    new HtmlItem('p', {}, 'Content for Section 2')
  )
)
```

## Example 43: Creating a Custom Dialog Box

### Shortcut Syntax:

```javascript
$html.dialog({ open: true },
  $html.h2`Dialog Title`,
  $html.p`This is a custom dialog box.`
)
```

### Long Syntax:

```javascript
new HtmlItem('dialog', { open: true },
  new HtmlItem('h2', {}, 'Dialog Title'),
  new HtmlItem('p', {}, 'This is a custom dialog box.')
)
```

## Example 44: Creating a Script Element

### Shortcut Syntax:

```javascript
$html.script({ src: 'path/to/script.js' })
```

### Long Syntax:

```javascript
new HtmlItem('script', { src: 'path/to/script.js' })
```

## Example 45: Creating a Fieldset Element

### Shortcut Syntax:

```javascript
$html.fieldset(
  $html.legend`Legend 1`,
  $html.p`Content for Legend 1`
)
```

### Long Syntax:

```javascript
new HtmlItem('fieldset', {},
  new HtmlItem('legend', {}, 'Legend 1'),
  new HtmlItem('p', {}, 'Content for Legend 1')
)
```

## Example 46: Creating a Canvas Element

### Shortcut Syntax:

```javascript
$html.canvas({ id: 'myCanvas', width: '200', height: '100' })
```

### Long Syntax:

```javascript
new HtmlItem('canvas', { id: 'myCanvas', width: '200', height: '100' })
```

## Example 47: Creating a Footer with Navigation Links

### Shortcut Syntax:

```javascript
$html.footer(
  $html.nav(
    $html.a({ href: '#home' }, 'Home'),
    $html.a({ href: '#about' }, 'About'),
    $html.a({ href: '#contact' }, 'Contact')
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('footer', {},
  new HtmlItem('nav', {},
    new HtmlItem('a', { href: '#home' }, 'Home'),
    new HtmlItem('a', { href: '#about' }, 'About'),
    new HtmlItem('a', { href: '#contact' }, 'Contact')
  )
)
```

## Example 48: Creating a Meter Element

### Shortcut Syntax:

```javascript
$html.meter({ value: '30', min: '0', max: '100' })
```

### Long Syntax:

```javascript
new HtmlItem('meter', { value: '30', min: '0', max: '100' })
```

## Example 49: Creating a Bolded Text Element

### Shortcut Syntax:

```javascript
$html.b`Important text`
```

### Long Syntax:

```javascript
new HtmlItem('b', {}, 'Important text')
```

## Example 50: Creating a Subscript Element

### Shortcut Syntax:

```javascript
$html.sub`Subscript`
```

### Long Syntax:

```javascript
new HtmlItem('sub', {}, 'Subscript')
```

## Example 51: Creating a Superscript Element

### Shortcut Syntax:

```javascript
$html.sup`Superscript`
```

### Long Syntax:

```javascript
new HtmlItem('sup', {}, 'Superscript')
```

## Example 52: Creating a Strikethrough Text Element

### Shortcut Syntax:

```javascript
$html.s`Strikethrough text`
```

### Long Syntax:

```javascript
new HtmlItem('s', {}, 'Strikethrough text')
```

## Example 53: Creating a Progress Bar Element

### Shortcut Syntax:

```javascript
$html.progress({ value: '75', max: '100' })
```

### Long Syntax:

```javascript
new HtmlItem('progress', { value: '75', max: '100' })
```

## Example 54: Creating a Marked Text Element

### Shortcut Syntax:

```javascript
$html.mark`Highlighted text`
```

### Long Syntax:

```javascript
new HtmlItem('mark', {}, 'Highlighted text')
```

## Example 55: Creating a Keyboard Input Element

### Shortcut Syntax:

```javascript
$html.kbd`Ctrl + C`
```

### Long Syntax:

```javascript
new HtmlItem('kbd', {}, 'Ctrl + C')
```

## Example 56: Creating a Inline Quote Element

### Shortcut Syntax:

```javascript
$html.q`"Inline quote"`
```

### Long Syntax:

```javascript
new HtmlItem('q', {}, '"Inline quote"')
```

## Example 57: Creating a Variable Element

### Shortcut Syntax:

```javascript
$html.var`x`
```

### Long Syntax:

```javascript
new HtmlItem('var', {}, 'x')
```

## Example 58: Creating a Sample Output Element

### Shortcut Syntax:

```javascript
$html.samp`Output`
```

### Long Syntax:

```javascript
new HtmlItem('samp', {}, 'Output')
```

## Example 59: Creating a Chat Box Interface

### Shortcut Syntax:

```javascript
$html.div({ class: 'chat-box' },
  $html.div({ class: 'chat-message received' }, 'Hey there!'),
  $html.div({ class: 'chat-message sent' }, 'Hi! How can I help you?')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'chat-box' },
  new HtmlItem('div', { class: 'chat-message received' }, 'Hey there!'),
  new HtmlItem('div', { class: 'chat-message sent' }, 'Hi! How can I help you?')
)
```

## Example 60: Creating an Interactive Timeline

### Shortcut Syntax:

```javascript
$html.section({ class: 'timeline' },
  $html.div({ class: 'event' },
    $html.h3`Event Title`,
    $html.p`Event Description`
  ),
  $html.div({ class: 'event' },
    $html.h3`Another Event`,
    $html.p`Description for another event.`
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('section', { class: 'timeline' },
  new HtmlItem('div', { class: 'event' },
    new HtmlItem('h3', {}, 'Event Title'),
    new HtmlItem('p', {}, 'Event Description')
  ),
  new HtmlItem('div', { class: 'event' },
    new HtmlItem('h3', {}, 'Another Event'),
    new HtmlItem('p', {}, 'Description for another event.')
  )
)
```

## Example 61: Creating a Custom Card Layout

### Shortcut Syntax:

```javascript
$html.div({ class: 'card' },
  $html.img({ src: 'path/to/image.jpg', alt: 'Card Image' }),
  $html.div({ class: 'card-content' },
    $html.h3`Card Title`,
    $html.p`Card Description`
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'card' },
  new HtmlItem('img', { src: 'path/to/image.jpg', alt: 'Card Image' }),
  new HtmlItem('div', { class: 'card-content' },
    new HtmlItem('h3', {}, 'Card Title'),
    new HtmlItem('p', {}, 'Card Description')
  )
)
```

## Example 62: Creating a Custom Navigation Menu

### Shortcut Syntax:

```javascript
$html.nav({ class: 'main-menu' },
  $html.ul(
    $html.li`Home`,
    $html.li`About`,
    $html.li`Services`,
    $html.li`Contact`
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('nav', { class: 'main-menu' },
  new HtmlItem('ul', {},
    new HtmlItem('li', {}, 'Home'),
    new HtmlItem('li', {}, 'About'),
    new HtmlItem('li', {}, 'Services'),
    new HtmlItem('li', {}, 'Contact')
  )
)
```

## Example 63: Creating a Notification Banner

### Shortcut Syntax:

```javascript
$html.div({ class: 'notification' }, 'New updates available!')
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'notification' }, 'New updates available!')
```

## Example 64: Creating an Event Registration Form

### Shortcut Syntax:

```javascript
$html.form({ class: 'registration-form' },
  $html.input({ type: 'text', placeholder: 'Full Name' }),
  $html.input({ type: 'email', placeholder: 'Email' }),
  $html.input({ type: 'tel', placeholder: 'Phone Number' }),
  $html.button({ type: 'submit' }, 'Register')
)
```

### Long Syntax:

```javascript
new HtmlItem('form', { class: 'registration-form' },
  new HtmlItem('input', { type: 'text', placeholder: 'Full Name' }),
  new HtmlItem('input', { type: 'email', placeholder: 'Email' }),
  new HtmlItem('input', { type: 'tel', placeholder: 'Phone Number' }),
  new HtmlItem('button', { type: 'submit' }, 'Register')
)
```

## Example 65: Creating a Custom Card Grid

### Shortcut Syntax:

```javascript
$html.div({ class: 'card-grid' },
  $html.div({ class: 'card' }, 'Card 1'),
  $html.div({ class: 'card' }, 'Card 2'),
  $html.div({ class: 'card' }, 'Card 3')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'card-grid' },
  new HtmlItem('div', { class: 'card' }, 'Card 1'),
  new HtmlItem('div', { class: 'card' }, 'Card 2'),
  new HtmlItem('div', { class: 'card' }, 'Card 3')
)
```

## Example 66: Creating a Product Catalog

### Shortcut Syntax:

```javascript
$html.section({ class: 'product-catalog' },
  $html.div({ class: 'product' },
    $html.img({ src: 'path/to/product1.jpg', alt: 'Product 1' }),
    $html.h3`Product 1`,
    $html.p`Description for Product 1`
  ),
  $html.div({ class: 'product' },
    $html.img({ src: 'path/to/product2.jpg', alt: 'Product 2' }),
    $html.h3`Product 2`,
    $html.p`Description for Product 2`
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('section', { class: 'product-catalog' },
  new HtmlItem('div', { class: 'product' },
    new HtmlItem('img', { src: 'path/to/product1.jpg', alt: 'Product 1' }),
    new HtmlItem('h3', {}, 'Product 1'),
    new HtmlItem('p', {}, 'Description for Product 1')
  ),
  new HtmlItem('div', { class: 'product' },
    new HtmlItem('img', { src: 'path/to/product2.jpg', alt: 'Product 2' }),
    new HtmlItem('h3', {}, 'Product 2'),
    new HtmlItem('p', {}, 'Description for Product 2')
  )
)
```

## Example 67: Creating a Poll Form

### Shortcut Syntax:

```javascript
$html.form({ class: 'poll-form' },
  $html.h3`Vote for your favorite:`,
  $html.input({ type: 'radio', name: 'poll', value: 'Option 1' }),
  $html.label`Option 1`,
  $html.input({ type: 'radio', name: 'poll', value: 'Option 2' }),
  $html.label`Option 2`,
  $html.input({ type: 'radio', name: 'poll', value: 'Option 3' }),
  $html.label`Option 3`,
  $html.button({ type: 'submit'

 }, 'Vote')
)
```

### Long Syntax:

```javascript
new HtmlItem('form', { class: 'poll-form' },
  new HtmlItem('h3', {}, 'Vote for your favorite:'),
  new HtmlItem('input', { type: 'radio', name: 'poll', value: 'Option 1' }),
  new HtmlItem('label', {}, 'Option 1'),
  new HtmlItem('input', { type: 'radio', name: 'poll', value: 'Option 2' }),
  new HtmlItem('label', {}, 'Option 2'),
  new HtmlItem('input', { type: 'radio', name: 'poll', value: 'Option 3' }),
  new HtmlItem('label', {}, 'Option 3'),
  new HtmlItem('button', { type: 'submit' }, 'Vote')
)
```

## Example 68: Creating a Data Grid

### Shortcut Syntax:

```javascript
$html.table(
  $html.thead(
    $html.tr(
      $html.th`Name`,
      $html.th`Age`,
      $html.th`Country`
    )
  ),
  $html.tbody(
    $html.tr(
      $html.td`John Doe`,
      $html.td`30`,
      $html.td`USA`
    ),
    $html.tr(
      $html.td`Alice Smith`,
      $html.td`25`,
      $html.td`Canada`
    )
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('table', {},
  new HtmlItem('thead', {},
    new HtmlItem('tr', {},
      new HtmlItem('th', {}, 'Name'),
      new HtmlItem('th', {}, 'Age'),
      new HtmlItem('th', {}, 'Country')
    )
  ),
  new HtmlItem('tbody', {},
    new HtmlItem('tr', {},
      new HtmlItem('td', {}, 'John Doe'),
      new HtmlItem('td', {}, '30'),
      new HtmlItem('td', {}, 'USA')
    ),
    new HtmlItem('tr', {},
      new HtmlItem('td', {}, 'Alice Smith'),
      new HtmlItem('td', {}, '25'),
      new HtmlItem('td', {}, 'Canada')
    )
  )
)
```

## Example 69: Creating a Chessboard

### Shortcut Syntax:

```javascript
$html.table(
  ...Array.from({ length: 8 }, (_, i) =>
    $html.tr(
      ...Array.from({ length: 8 }, (_, j) =>
        $html.td({ class: (i + j) % 2 === 0 ? 'white' : 'black' })
      )
    )
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('table', {},
  ...Array.from({ length: 8 }, (_, i) =>
    new HtmlItem('tr', {},
      ...Array.from({ length: 8 }, (_, j) =>
        new HtmlItem('td', { class: (i + j) % 2 === 0 ? 'white' : 'black' })
      )
    )
  )
)
```

## Example 70: Creating a Molecular Structure

### Shortcut Syntax:

```javascript
$html.div(
  $html.span({ class: 'atom', id: 'hydrogen' }, 'H'),
  $html.span({ class: 'atom', id: 'oxygen' }, 'O'),
  $html.span({ class: 'atom', id: 'hydrogen' }, 'H')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', {},
  new HtmlItem('span', { class: 'atom', id: 'hydrogen' }, 'H'),
  new HtmlItem('span', { class: 'atom', id: 'oxygen' }, 'O'),
  new HtmlItem('span', { class: 'atom', id: 'hydrogen' }, 'H')
)
```

## Example 71: Creating a Constellation Map

### Shortcut Syntax:

```javascript
$html.svg({ width: '300', height: '300' },
  $html.circle({ cx: '150', cy: '150', r: '100', fill: 'black' }),
  $html.circle({ cx: '100', cy: '100', r: '5', fill: 'white' }),
  $html.circle({ cx: '200', cy: '200', r: '5', fill: 'white' })
)
```

### Long Syntax:

```javascript
new HtmlItem('svg', { width: '300', height: '300' },
  new HtmlItem('circle', { cx: '150', cy: '150', r: '100', fill: 'black' }),
  new HtmlItem('circle', { cx: '100', cy: '100', r: '5', fill: 'white' }),
  new HtmlItem('circle', { cx: '200', cy: '200', r: '5', fill: 'white' })
)
```

## Example 72: Creating a Weather Widget

### Shortcut Syntax:

```javascript
$html.div({ class: 'weather-widget' },
  $html.span({ class: 'icon', 'data-icon': 'sun' }),
  $html.span({ class: 'temperature' }, '25°C'),
  $html.span({ class: 'description' }, 'Sunny')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'weather-widget' },
  new HtmlItem('span', { class: 'icon', 'data-icon': 'sun' }),
  new HtmlItem('span', { class: 'temperature' }, '25°C'),
  new

 HtmlItem('span', { class: 'description' }, 'Sunny')
)
```

## Example 73: Creating a Musical Staff

### Shortcut Syntax:

```javascript
$html.div({ class: 'music-staff' },
  ...Array.from({ length: 5 }, () =>
    $html.div({ class: 'music-note' })
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'music-staff' },
  ...Array.from({ length: 5 }, () =>
    new HtmlItem('div', { class: 'music-note' })
  )
)
```

## Example 74: Generating a Color Palette

### Shortcut Syntax:

```javascript
$html.div({ class: 'color-palette' },
  ...['#FF5733', '#33FF57', '#5733FF', '#FFFF33'].map(color =>
    $html.div({ class: 'color-sample', style: `background-color: ${color}` })
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'color-palette' },
  ...['#FF5733', '#33FF57', '#5733FF', '#FFFF33'].map(color =>
    new HtmlItem('div', { class: 'color-sample', style: `background-color: ${color}` })
  )
)
```

## Example 75: Building a Progress Bar

### Shortcut Syntax:

```javascript
$html.div({ class: 'progress-bar' },
  $html.div({ class: 'progress-fill', style: 'width: 70%' })
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'progress-bar' },
  new HtmlItem('div', { class: 'progress-fill', style: 'width: 70%' })
)
```

## Example 76: Constructing a Pixel Art Canvas

### Shortcut Syntax:

```javascript
$html.div({ class: 'pixel-canvas' },
  ...Array.from({ length: 100 }, () =>
    $html.div({ class: 'pixel' })
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'pixel-canvas' },
  ...Array.from({ length: 100 }, () =>
    new HtmlItem('div', { class: 'pixel' })
  )
)
```

## Example 77: Creating a Starry Night Sky

### Shortcut Syntax:

```javascript
$html.div({ class: 'starry-sky' },
  ...Array.from({ length: 50 }, () =>
    $html.span({ class: 'star' })
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'starry-sky' },
  ...Array.from({ length: 50 }, () =>
    new HtmlItem('span', { class: 'star' })
  )
)
```

## Example 78: Designing a To-Do List

### Shortcut Syntax:

```javascript
$html.div({ class: 'todo-list' },
  $html.h3('Today\'s Tasks'),
  $html.ul(
    $html.li({ class: 'task' }, 'Complete project proposal'),
    $html.li({ class: 'task' }, 'Buy groceries'),
    $html.li({ class: 'task' }, 'Call the client')
  ),
  $html.input({ type: 'text', placeholder: 'Add a task' }),
  $html.button('Add')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'todo-list' },
  new HtmlItem('h3', {}, 'Today\'s Tasks'),
  new HtmlItem('ul', {},
    new HtmlItem('li', { class: 'task' }, 'Complete project proposal'),
    new HtmlItem('li', { class: 'task' }, 'Buy groceries'),
    new HtmlItem('li', { class: 'task' }, 'Call the client')
  ),
  new HtmlItem('input', { type: 'text', placeholder: 'Add a task' }),
  new HtmlItem('button', {}, 'Add')
)
```

## Example 79: Building a Simple Calculator

### Shortcut Syntax:

```javascript
$html.div({ class: 'calculator' },
  $html.input({ type: 'text', class: 'display', value: '0' }),
  $html.div(
    $html.button('7'),
    $html.button('8'),
    $html.button('9'),
    $html.button('+')
  ),
  // ... rest of the calculator buttons
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'calculator' },
  new HtmlItem('input', { type: 'text', class: 'display', value: '0' }),
  new HtmlItem('div', {},
    new HtmlItem('button', {}, '7'),
    new HtmlItem('button', {}, '8'),
    new HtmlItem('button', {}, '9'),
    new HtmlItem('button', {}, '+')
  ),
  // ... rest of the calculator buttons
)
```

## Example 80: Constructing a Simple Chat Interface

### Shortcut Syntax:

```javascript
$html.div({ class: 'chat-container' },
  $html.div({ class: 'chat-messages' }),
  $html.input({ type: 'text', class: 'message-input', placeholder: 'Type your message...' }),
  $html.button('Send')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'chat-container' },
  new HtmlItem('div', { class: 'chat-messages' }),
  new HtmlItem('input', { type: 'text', class: 'message-input', placeholder: 'Type your message...' }),
  new HtmlItem('button', {}, 'Send')
)
```

## Example 81: Generating a Digital Clock

### Shortcut Syntax:

```javascript
$html.div({ class: 'clock' },
  $html.span({ class: 'hour' }),
  $html.span({ class: 'minute' }),
  $html.span({ class: 'second' })
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'clock' },
  new HtmlItem('span', { class: 'hour' }),
  new HtmlItem('span', { class: 'minute' }),
  new HtmlItem('span', { class: 'second' })
)
```

## Example 82: Building a Modal Popup

### Shortcut Syntax:

```javascript
$html.div({ class: 'modal' },
  $html.div({ class: 'modal-content' },
    $html.span({ class: 'close' }, '×'),
    $html.p('This is a modal popup!')
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'modal' },
  new HtmlItem('div', { class: 'modal-content' },
    new HtmlItem('span', { class: 'close' }, '×'),
    new HtmlItem('p', {}, 'This is a modal popup!')
  )
)
```

## Example 83: Designing a Progress Bar

### Shortcut Syntax:

```javascript
$html.div({ class: 'progress-bar' },
  $html.div({ class: 'progress' })
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'progress-bar' },
  new HtmlItem('div', { class: 'progress' })
)
```

## Example 84: Constructing a Video Player

### Shortcut Syntax:

```javascript
$html.div({ class: 'video-player' },
  $html.video({ src: 'video.mp4', controls: true })
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'video-player' },
  new HtmlItem('video', { src: 'video.mp4', controls: true })
)
```

## Example 85: Formulating a Carousel

### Shortcut Syntax:

```javascript
$html.div({ class: 'carousel' },
  ...Array.from({ length: 5 }, (_, i) =>
    $html.img({ src: `image_${i}.jpg`, alt: `Image ${i}` })
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'carousel' },
  ...Array.from({ length: 5 }, (_, i) =>
    new HtmlItem('img', { src: `image_${i}.jpg`, alt: `Image ${i}` })
  )
)
```

## Example 86: Building a Contact Card

### Shortcut Syntax:

```javascript
$html.div({ class: 'contact-card' },
  $html.img({ src: 'avatar.png', alt: 'Profile Picture' }),
  $html.h3('John Doe'),
  $html.p('john@example.com')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'contact-card' },
  new HtmlItem('img', { src: 'avatar.png', alt: 'Profile Picture' }),
  new HtmlItem('h3', {}, 'John Doe'),
  new HtmlItem('p', {}, 'john@example.com')
)
```

## Example 87: Constructing a Timeline

### Shortcut Syntax:

```javascript
$html.div({ class: 'timeline' },
  ...Array.from({ length: 5 }, (_, i) =>
    $html.div({ class: 'timeline-item' }, `Event ${i + 1}`)
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'timeline' },
  ...Array.from({ length: 5 }, (_, i) =>
    new HtmlItem('div', { class: 'timeline-item' }, `Event ${i + 1}`)
  )
)
```

## Example 88: Creating an Audio Player

### Shortcut Syntax:

```javascript
$html.div({ class: 'audio-player' },
  $html.audio({ src: 'audio.mp3', controls: true })
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'audio-player' },
  new HtmlItem('audio', { src: 'audio.mp3', controls: true })
)
```

## Example 89: Crafting a Progress Bar

### Shortcut Syntax:

```javascript
$html.div({ class: 'progress-bar', style: 'width: 70%;' })
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'progress-bar', style: 'width: 70%;' })
```

## Example 90: Generating a Dropdown Menu

### Shortcut Syntax:

```javascript
$html.select({ class: 'dropdown' },
  $html.option({ value: '1' }, 'Option 1'),
  $html.option({ value: '2' }, 'Option 2'),
  $html.option({ value: '3' }, 'Option 3')
)
```

### Long Syntax:

```javascript
new HtmlItem('select', { class: 'dropdown' },
  new HtmlItem('option', { value: '1' }, 'Option 1'),
  new HtmlItem('option', { value: '2' }, 'Option 2'),
  new HtmlItem('option', { value: '3' }, 'Option 3')
)
```

## Example 91: Constructing a Notification Badge

### Shortcut Syntax:

```javascript
$html.span({ class: 'notification-badge' }, '10')
```

### Long Syntax:

```javascript
new HtmlItem('span', { class: 'notification-badge' }, '10')
```

## Example 92: Designing a Footer

### Shortcut Syntax:

```javascript
$html.footer({ class: 'site-footer' },
  $html.p('© 2023, All rights reserved.')
)
```

### Long Syntax:

```javascript
new HtmlItem('footer', { class: 'site-footer' },
  new HtmlItem('p', {}, '© 2023, All rights reserved.')
)
```

## Example 93: Creating a Login Form

### Shortcut Syntax:

```javascript
$html.form({ class: 'login-form' },
  $html.input({ type: 'text', placeholder: 'Username' }),
  $html.input({ type: 'password', placeholder: 'Password' }),
  $html.button('Login')
)
```

### Long Syntax:

```javascript
new HtmlItem('form', { class: 'login-form' },
  new HtmlItem('input', { type: 'text', placeholder: 'Username' }),
  new HtmlItem('input', { type: 'password', placeholder: 'Password' }),
  new HtmlItem('button', {}, 'Login')
)
```

## Example 94: Building a Video Player

### Shortcut Syntax:

```javascript
$html.video({ src: 'video.mp4', controls: true })
```

### Long Syntax:

```javascript
new HtmlItem('video', { src: 'video.mp4', controls: true })
```

## Example 95: Constructing a Timeline

### Shortcut Syntax:

```javascript
$html.div({ class: 'timeline' },
  $html.div({ class: 'event' }, 'Event 1'),
  $html.div({ class: 'event' }, 'Event 2'),
  $html.div({ class: 'event' }, 'Event 3')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'timeline' },
  new HtmlItem('div', { class: 'event' }, 'Event 1'),
  new HtmlItem('div', { class: 'event' }, 'Event 2'),
  new HtmlItem('div', { class: 'event' }, 'Event 3')
)
```

## Example 96: Generating an Image Gallery

### Shortcut Syntax:

```javascript
$html.div({ class: 'image-gallery' },
  ...Array.from({ length: 6 }, (_, i) =>
    $html.img({ src: `image_${i + 1}.jpg`, alt: `Image ${i + 1}` })
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'image-gallery' },
  ...Array.from({ length: 6 }, (_, i) =>
    new HtmlItem('img', { src: `image_${i + 1}.jpg`, alt: `Image ${i + 1}` })
  )
)
```

## Example 97: Creating a Contact Card

### Shortcut Syntax:

```javascript
$html.div({ class: 'contact-card' },
  $html.h3('John Doe'),
  $html.p('johndoe@example.com'),
  $html.p('123-456-7890')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'contact-card' },
  new HtmlItem('h3', {}, 'John Doe'),
  new HtmlItem('p', {}, 'johndoe@example.com'),
  new HtmlItem('p', {}, '123-456-7890')
)
```

## Example 98: Designing a Product Card

### Shortcut Syntax:

```javascript
$html.div({ class: 'product-card' },
  $html.img({ src: 'product.jpg', alt: 'Product' }),
  $html.h4('Product Name'),
  $html.p('$19.99')
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'product-card' },
  new HtmlItem('img', { src: 'product.jpg', alt: 'Product' }),
  new HtmlItem('h4', {}, 'Product Name'),
  new HtmlItem('p', {}, '$19.99')
)
```

## Example 99: Generating a Countdown Timer

### Shortcut Syntax:

```javascript
$html.div({ class: 'countdown-timer' }, '03:25:10')
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'countdown-timer' }, '03:25:10')
```

## Example 100: Crafting an About Us Section

### Shortcut Syntax:

```javascript
$html.section({ class: 'about-us' },
  $html.h2('About Us'),
  $html.p('This is our story...')
)
```

### Long Syntax:

```javascript
new HtmlItem('section', { class: 'about-us' },
  new HtmlItem('h2', {}, 'About Us'),
  new HtmlItem('p', {}, 'This is our story...')
)
```

## Example 101: Displaying an Animated SVG

### Shortcut Syntax:

```javascript
$html.svg({ width: '100', height: '100' },
  $html.circle({
    cx: '50',
    cy: '50',
    r: '40',
    fill: 'transparent',
    'stroke-width': '8',
    stroke: 'blue',
    'stroke-dasharray': '251',
    'stroke-dashoffset': '251',
    animate: [
      {
        attributeName: 'stroke-dashoffset',
        from: '251',
        to: '0',
        dur: '2s',
        fill: 'freeze'
      }
    ]
  })
)
```

### Long Syntax:

```javascript
new HtmlItem('svg', { width: '100', height: '100' },
  new HtmlItem('circle', {
    cx: '50',
    cy: '50',
    r: '40',
    fill: 'transparent',
    'stroke-width': '8',
    stroke: 'blue',
    'stroke-dasharray': '251',
    'stroke-dashoffset': '251'
  },
  new HtmlItem('animate', {
    attributeName: 'stroke-dashoffset',
    from: '251',
    to: '0',
    dur: '2s',
    fill: 'freeze'
  }))
)
```

## Example 102: Constructing a Card Component

### Shortcut Syntax:

```javascript
$html.div({ class: 'card' },
  $html.img({ src: 'image.jpg', alt: 'Image', class: 'card-image' }),
  $html.div({ class: 'card-content' },
    $html.h2('Card Title'),
    $html.p('Card Description')
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'card' },
  new HtmlItem('img', { src: 'image.jpg', alt: 'Image', class: 'card-image' }),
  new HtmlItem('div', { class: 'card-content' },
    new HtmlItem('h2', {}, 'Card Title'),
    new HtmlItem('p', {}, 'Card Description')
  )
)
```

## Example 103: Building an Accordion

### Shortcut Syntax:

```javascript
$html.div({ class: 'accordion' },
  $html.div({ class: 'accordion-item' },
    $html.div({ class: 'accordion-title' }, 'Section 1'),
    $html.div({ class: 'accordion-content' }, 'Content 1')
  ),
  $html.div({ class: 'accordion-item' },
    $html.div({ class: 'accordion-title' }, 'Section 2'),
    $html.div({ class: 'accordion-content' }, 'Content 2')
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'accordion' },
  new HtmlItem('div', { class: 'accordion-item' },
    new HtmlItem('div', { class: 'accordion-title' }, 'Section 1'),
    new HtmlItem('div', { class: 'accordion-content' }, 'Content 1')
  ),
  new HtmlItem('div', { class: 'accordion-item' },
    new HtmlItem('div', { class: 'accordion-title' }, 'Section 2'),
    new HtmlItem('div', { class: 'accordion-content' }, 'Content 2')
  )
)
```

## Example 104: Creating a Notification Box

### Shortcut Syntax:

```javascript
$html.div({ class: 'notification-box' }, 'This is a notification')
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'notification-box' }, 'This is a notification')
```

## Example 105: Designing a Timeline

### Shortcut Syntax:

```javascript
$html.div({ class: 'timeline' },
  $html.div({ class: 'timeline-item' },
    $html.div({ class: 'timeline-content' }, 'Event 1')
  ),
  $html.div({ class: 'timeline-item' },
    $html.div({ class: 'timeline-content' }, 'Event 2')
  ),
  $html.div({ class: 'timeline-item' },
    $html.div({ class: 'timeline-content' }, 'Event 3')
  )
)
```

### Long Syntax:

```javascript
new HtmlItem('div', { class: 'timeline' },
  new HtmlItem('div', { class: 'timeline-item' },
    new HtmlItem('div', { class: 'timeline-content' }, 'Event 1')
  ),
  new HtmlItem('div', { class: 'timeline-item' },
    new HtmlItem('div', { class: 'timeline-content' }, 'Event 2')
  ),
  new HtmlItem('div', { class: 'timeline-item' },
    new HtmlItem('div', { class: 'timeline-content' }, 'Event 3')
  )
)
```