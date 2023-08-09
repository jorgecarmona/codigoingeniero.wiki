# CSS Guidelines
This document defines formatting and style rules for HTML and CSS. It aims at improving collaboration, code quality, and enabling supporting infrastructure. It applies to raw, working files that use HTML and CSS.

## Indendation
Indent by 2 spaces at a time.

Don’t use tabs or mix tabs and spaces for indentation.
```
<ul>
  <li>Fantastic
  <li>Great
</ul>
```
```
.example {
  color: blue;
}
```
## Capitalization
Use only lowercase.

All code has to be lowercase: This applies to HTML element names, attributes, attribute values (unless text/CDATA), CSS selectors, properties, and property values (with the exception of strings).

### Good
```
<!-- Recommended -->
<img src="google.png" alt="Google">
```

### Bad
```
<!-- Not recommended -->
<A HREF="/">Home</A>
```

### Good
```
/* Recommended */
color: #e5e5e5;
```
### Bad
```
/* Not recommended */
color: #E5E5E5;
```

## Names & Capitalization
ID names should be in `lowerCamelCase`.

```
#pageContainer {
```
Class names should be in `kebab-case`

```
.my-class-name {
```
HTML elements should be in `lowercase`.
```
body, div {
```

## ID selectors
While it is possible to select elements by ID in CSS, it should generally be considered an anti-pattern. ID selectors introduce an unnecessarily high level of [specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity) to your rule declarations, and they are not reusable.

## Selectors
Selectors should be on a single line, with a space after the last selector, followed by an opening brace. A selector block should end with a closing curly brace that is unindented and on a separate line. A blank line should be placed between each selector block. Selectors should never be indented.

```
selector {
}
```
```
selector {
}
```
Multiple selectors should each be on a single line, with no space after each comma.
```
selector1,
selector2,
selector3,
selector4 {
}
```
When selecting HTML elements, write the selector in lowercase.

### Good
```
div { /* Okay */
```
### Bad
```
DIV { /* Not okay */
```

## Property-Value Pairs
Property-value pairs should be listed starting on the line after the opening curly brace. Each pair should:

* be on its own line;
* be indented one level;
* have a single space after the colon that separates the property name from the property value; and
* end in a semicolon.

```
selector {
  name: value;
  name: value;
}
```

Multiple property-value pairs should be listed in alphabetical order by property.

### Good
```
/* Okay */
body {
  background: #000;
  font-weight: normal;
  width: 500px;
}
```

### Bad
```
/* Not okay */
body {
  font-weight: normal;
  width: 500px;
  background: #000;
}
```

For properties with multiple values, separate each value with a single space following the comma(s).
```
font-family: Helvetica, sans-serif;
```

If a single value contains any spaces, that value must be enclosed within double quotation marks.

```
font-family: "Lucida Grande", Helvetica, sans-serif;
```

## Colors
When denoting color using hexadecimal notation, use all capital letters. Both three-digit and six-digit hexadecimal notation are acceptable; if it’s possible to specify the desired color using three-digit hexadecimal notation, do so as you’ll save the end-user a few bytes of download time.

```
  color: #FFF;    /* Okay */
  color: #FE9848; /* Okay */
  color: #fff;    /* Not okay */
```

## Dimensions
When denoting the dimensions — that is, the width or height — of an element or its margins, borders, or padding, specify the units in either em, px, or %. If the value of the width or height is 0, do not specify units.

```
  width: 12px;  /* Okay */
  width: 12%;   /* Okay */
  width: 12em;  /* Okay */
  width: 12rem; /* Okay */
  width: 0;     /* Okay */
  width: 12;    /* Not okay */
  width: 0px;   /* Not okay */
```

## Border
Use 0 instead of none to specify that a style has no border.

### Good
```
.foo {
  border: 0;
}
```

### Bad
```
.foo {
  border: none;
}
```