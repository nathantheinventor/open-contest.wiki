A large portion of the server, the Python module, is devoted to generating HTML files. This module uses a custom technique for generating HTML.

# General usage
```python3
h.html(
    h.head(
        h.title("My title")
    ),
    h.body(
        h.div(id="my-div", contents=[
            h.div(cls="my-second-div", contents=[
                h.p("My content")
            )
        )
   )
)
```
would be translated to
```html
<html>
    <head>
        <title>My title</title>
    </head>
    <body>
        <div id="my-div">
            <div class="my-second-div">
                <p>My content</p>
            </div>
        </div>
    </body>
</html>
```
Note the following:
* Contents of an element can be declared as positional arguments or as a list in the keyword `contents`.
* The keyword `cls` translates into the HTML property `class`. Python's syntax does not allow using the keyword `class` in this context.
* Contents of an element can be any object that can be turned into a string.