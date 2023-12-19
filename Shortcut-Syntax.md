# 1. Getting a set of elements

```javascript
$html(...)
```

Will be transformed to:

```javascript
new Html(...)
```

# 2. Getting an element

```javascript
$html[tagName]({}, ...)
```

Will be transformed to:

```javascript
new HtmlItem(tagName, {}, ...)
```