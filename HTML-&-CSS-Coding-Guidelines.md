# HTML Guidelines
## Use Lowercase Element Names

### Good
```
<body>
<p>This is a paragraph.</p>
</body>
```

### Bad
```
<BODY>
<P>This is a paragraph.</P>
</BODY>
```

## Use Lowercase Attribute Names
### Good
```
<a href="https://www.w3schools.com/html/">Visit our HTML tutorial</a>
```

### Bad
```
<a HREF="https://www.w3schools.com/html/">Visit our HTML tutorial</a>
```

## Always Specify alt, width, and height for Images
Always specify the alt attribute for images. This attribute is important if the image for some reason cannot be displayed.
Also, always define the width and height of images. This reduces flickering, because the browser can reserve space for the image before loading.

### Good
```
<img src="html5.gif" alt="HTML5" style="width:128px;height:128px">
```

### Bad
```
<img src="html5.gif">
```

## Spaces and Equal Signs
HTML allows spaces around equal signs. But space-less is easier to read and groups entities better together.

### Good
```
<link rel="stylesheet" href="styles.css">
```
### Bad
```
<link rel = "stylesheet" href = "styles.css">
```

## Never Skip the <title> Element
The `<title>` element is required in HTML.

The contents of a page title is very important for search engine optimization (SEO)! The page title is used by search engine algorithms to decide the order when listing pages in search results.

The `<title>` element:

defines a title in the browser toolbar
provides a title for the page when it is added to favorites
displays a title for the page in search-engine results
So, try to make the title as accurate and meaningful as possible:

```
<title>HTML Style Guide and Coding Conventions</title>
```

* Structure your HTML with appropriate [SEMANTIC ELEMENTS](https://codigoingeniero.com/html-semantico/).
* Indent your code consistently for readability.

# CSS Guidelines
* Use external CSS files to separate style from structure.