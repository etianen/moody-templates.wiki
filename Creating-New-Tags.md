Most template engines come with a huge list of built-in tags, and expose complex APIs for building new ones. **moody-templates** is different.

Because moody-templates allows native Python expressions to be used in your template, writing a new template tag is often a case of writing a normal Python function.

    {% from your_module import your_function %}
    
    {{ your_function(arg1, arg2) }}
    
If your function generates HTML, then you can use it with the {% render %} tag.

    {% from your_module import your_function %}
    
    {% render your_function(arg1, arg2) %}
    
If you really want to create your own custom tag syntax (called a 'macro'), then you should start by checking out the moody-templates source code. It's very well documented, and there are many examples of how to define new template macros.