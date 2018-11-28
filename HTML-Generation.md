# Introduction
All web pages in OpenContest are static HTML files. These files are generated when the data behind them changes, rather than when the user requests the page as in a traditional server app. This approach has advantages and disadvantages, but its key benefit is that web pages do not need to be generated when the user requests the page, potentially reducing load time.

# Basic Usage
The HTML generation uses the code in the `src/main/generator/` folder. The HTML generation uses a custom library for generating HTML from Python code defined in `src/main/generator/lib/htmllib.py`. This library allows meta-programming of HTML in Python, formatting Python code similarly to HTML. For example, to produce the HTML code
```html
<div>
    <span style="color: green;">Hello</span>
</div>
```  
you would write the code
```python3
h.div(
    h.span("Hello", style="color: green;")
)
```

# Predefined Tags
The following HTML tags are predefined and do not require the `h.` prefix:  
* `head`
* `title`
* `body`
* `div`
* `a`
* `p`
* `h1`
* `h2`
* `h3`

# Contents Keyword
In this library, the contents of an element are denoted by positional arguments, and HTML attributes are denoted by keyword arguments. However, Python requires that keyword arguments come after positional arguments, and this policy can force you to write code that is harder to read. For example, to create the HTML
```html
<div id="my-id">
    <span style="color: green;">Hello</span>
</div>
```  
you would have to write the code
```python3
h.div(
    h.span("Hello", style="color: green;"),
    id="my-id"
)
```

To account for this situation, the library allows you to specify the contents of an element in a list passed with the `contents` keyword. This creates somewhat cleaner code:
```python3
h.div(id="my-id", contents=[
    h.span("Hello", style="color: green;")
])
```

# Class Keyword
The word `class` is a keyword in Python, so you cannot use it as an attribute name. Instead, the library allows you to use `cls` as the attribute name and this is translated into `class`. Thus to create the HTML
```html
<div class="my-class"></div>
```

you would write the code
```python3
div(cls="my-class")
```

# Contents
The contents of an element do not need to be HTML elements from this library. For example, in the span example above, the content of the span is a string. The contents of an element can be any object, and it will be evaluated using the `str()` function.

This approach allows for greater modularity, since you can write HTML for different pieces of a page and pass them as the contents of an HTML element. The library includes the class `UIElement`, subclasses of which need merely to define a constructor that returns some HTML. For example, you could create the class
```python3
class Row(UIElement):
    def __init__(self, x, y, z):
        self.html = tr(
            td(x),
            td(y),
            td(z)
        )
```
and then use it in the code
```python3
table(
    Row(1, 2, 3),
    Row(4, 5, 6)
)
```