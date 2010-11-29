Autoescaping is important when rendering HTML templates, as it ensures that no unintentional HTML tags are rendered.

Creating a template whose name ends with '.html', '.htm', '.xhtml' or '.xml' will enable autoescaping for the template. This means that any variables will be automatically escaped before rendering.

For example, consider this template:

    <h1>{{message}}</h1>
    
Creating this template with the name 'test.html' then rendering it with a message of '&lt;b&gt;Hello world&lt;/b&gt;' will result in:

    <h1>&lt;b&gt;Hello world&lt;/b&gt;</h1>
    
Sometimes you don't want to escape a template value. This is where the {% render %} tag comes in.

    <h1>{% render message %}</h1>
    
Now when you render this template, you will get:

    <h1><b>Hello world</b></h1>
    

## Overriding the default autoescaping behaviour

In general, the default autoescaping behaviour is just perfect. However, sometimes you want to disable autoescaping for a particular template. You can do this by compiling the template like this:

    >>> moody.compile(template_src, name="test.html", meta={"__autoescape__": None})
    
You can also specify your own autoescaping function like this:

    >>> moody.compile(template_src, name="test.html", meta={"__autoescape__": custom_autoescape_func})