**moody-templates** is really easy to use.

    >>> import moody
    
    >>> moody.render("{{message}}", message="Hello world")
    "Hello World".
    
Here's a more complex template:

    >>> template = """
            <h1>{{title}}</h1>
            <ul>
                {% for item in items %}
                    <li>{{item}}</li>
                {% endfor %}
            </ul>
        """
        
    >>> moody.render(template, title="Hello world", items=["foo", "bar"])
    
The above template would be rendered as:

    <h1>Hello world</h1>
    <ul>
    
            <li>foo</li>
            
            <li>bar</li>
            
    </ul>
    
You can find a complete guide to all available tags in the [[Complete Tag Reference]].


## Compiled templates

For convenience and performance, moody-templates allows you to compile template strings for future use.

    >>> template = moody.compile("<h1>{{message}}</h1>")
    
    >>> template.render(message="Hello world")
    "<h1>Hello world</h1>"
    
For easy debugging, you can give your compiled template a name.

    >>> template = moody.compile("<h1>{{message}}</h1>", name="template.html")
    
    >>> try:
    ...     template.render()
    ... except moody.TemplateError as ex:
    ...     str(ex)
    
    "name 'message' is not defined ['template.html' on line 1]"


## Autoescaping

Autoescaping important for rendering html templates. If your template name ends with '.html' or '.htm', autoescaping will be enabled for the template.

    >>> template = moody.compile("<h1>{{message}}</h1>", name="template.html")
    
    >>> template.render(message="<b>Hello</b> world")
    "<h1>&lt;b&gt;Hello&lt;/b&gt; world</h1>"
    
Please see [[Autoescaping]] for more information.
    
    
## Template loaders

It's much more convenient to load templates from disk than embedding them as strings in your python source code.

    >>> loader = moody.make_loader("/your/template/dir")
    
    >>> loader.render("template.html", message="Hello world")
    
The template loader caches all compiled templates, so it's nice and fast.

Make sure that directories are separated using a forward slash '/', even on Windows.

Find out more in [[Template Loaders]].


## Line macros

In all the previous examples, template logic was expressed as discrete macro tags, like the following:

    {% if items %}
        <ul>
            {% for item in items %}
                <li>{{item}}</li>
            {% endfor %}
        </ul>
    {% endif %}

The above template, while easy to understand, will contain a great deal of unnecessary whitespace when rendered. This is because moody leaves all whitespace in your templates untouched. Such behaviour is typically a good thing, as there are plenty of cases when whitespace is important (plain text email, &lt;pre&gt; tags). For reference, the above template would render like this:

    <ul>

            <li>item 1</li>

            <li>item 1</li>

    </ul>

However, to save bandwidth and produce easier-to-read templates, moody allows an alternative line-based syntax that creates more compact output. It looks like this:

    %% if items
        <ul>
            %% for item in items
                <li>{{item}}</li>
            %% endfor
        </ul>
    %% endif

The above template would render as follows:

    <ul>
            <li>item 1</li>
            <li>item 1</li>
    </ul>