**moody-templates** is really easy to use.

    >>> import moody
    
    >>> moody.render("{{message}}", message="Hello world")
    "Hello World".
    
Here's a more complex template:

    >>> TEMPLATE = """
            <h1>{{title}}</h1>
            <ul>
                {% for item in items %}
                    <li>{{items}}</li>
                {% endfor %}
            </ul>
        """
        
    >>> moody.render(TEMPLATE, title="Hello world", items=["foo", "bar"])
    
The above template would be rendered as:

    <h1>Hell world</h1>
    <ul>
    
            <li>foo</li>
            
            <li>bar</li>
            
    </ul>
    
You can find a complete guide to all available tags in the [[Complete Tag Reference]].


## Compiled templates

For convenience and performance, moody-templates allows you to compile template strings into compiled Template objects for future re-use.

    template = moody.compile("<h1>{{message}}</h1>")
    
    template.render(message="Hello world")
    # "<h1>Hello world</h1>"
    
For easy debugging, you can give a compiled template a name.

    template = moody.compile("<h1>{{message}}</h1>", name="template.html")
    
    try:
    
        template.render()
        
    except moody.TemplateError as ex:
    
        str(ex)
        # "name 'message' is not defined ['template.html' on line 1]"
        
        ex.__cause__
        # NameError("name 'message' is not defined",)
        

## Autoescaping

Autoescaping values is important for rendering html templates. If your template name ends with '.html' or '.htm',
autoescaping will be enabled for the template.

    template = moody.compile("<h1>{{message}}</h1>")
    
    template.render(message="<b>Hello</b> world")
    # "<h1>&lt;b&gt;Hello&lt;/b&gt; world</h1>"
    
Sometimes you don't want to autoescape a value. In this case, just use the {% render %} tag.

    template = moody.compile("<h1>{% render message %}</h1>")
    
    template.render(message="<b>Hello</b> world")
    # "<h1><b>Hello</b> world</h1>"
    
    
## Template loaders

It's much more convenient to load templates from disk than embedding them as strings in your python source code.

    loader = moody.make_loader("/your/template/dir", "/other/template/dir")
    
    loader.render("template.html", message="Hello world")

When loading a template, you can specify multiple template names and the first template that exists will be rendered.

    loader.render("template.html", "fallback-template.html", message="Hello world")

The template loader caches all compiled templates, so it's nice and fast. Template directories are checked from left to right, in the order that they are specified.