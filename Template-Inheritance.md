Template inheritance is a convenient way of reusing template layouts in a large project.

This is best shown by example.

    <html>
        <head>
            <title>{% block title %}Hello world{% endblock %}</title>
        </head>
        <body>
            {% block body %}{% endblock %}
        </body>
    </html>
    
If you render this template, then you will get:

    <html>
        <head>
            <title>Hello world</title>
        </head>
        <body>
            
        </body>
    </html>
   
    
## Creating a child template

You can reuse the layout of the above template by creating a child template like this:

    {% extends "parent.html" %}
    
    {% block body %}
        <p>Hello world!</p>
    {% endblock %}
    
Rendering this template will give:

    <html>
        <head>
            <title>Hello world</title>
        </head>
        <body>
        
                <p>Hello world!</p>
            
        </body>
    </html>
    
Looking at the example child template, you can see that it has been defined using an {% extends %} tag. This tells the template engine to load in the named template, and substitute in the new template blocks for the old.

Because the child template does not define a title block, the default value from the parent is used instead.


## Including content from the parent template

Here's another child template that defines a new title block.

    {% extends "parent.html" %}
    
    {% block title %}About - {% super %}{% endblock %}
    
This template would be rendered to:

    <html>
        <head>
            <title>About - Hello world</title>
        </head>
        <body>
            
        </body>
    </html>
    
The important thing to note is the {% super %} tag. This will be replaced with the value of the block in the parent template, allowing you to further build on the inherited value.