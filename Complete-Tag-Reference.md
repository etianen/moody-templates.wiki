**moody-templates** ships with a comprehensive set of built-in tags.


## block

Defines an inheritable chunk of template.

    {% block name %}
        Hello world
    {% endblock %}
    
Please see [[Template Inheritance]] for more information.


## extends

Allows a template to inherit layout from a parent template.

    {% extends "parent-template.html" %}
    
Please see [[Template Inheritance]] for more information.


## for

Loops over items in a list.

    {% for item in list %}
        {{item}}
    {% endfor %}
    
You can also expand lists into variables, like so:

    {% for key, value in mapping.items %}
        {{key}}: {{value}}
    {% endfor %}


## if

Renders a template block if an expression evaluates to 'True'.

    {% if name == "Dave" %}
        Hello Dave
    {% elif name == "world" %}
        Hello world
    {% else %}
        Who are you?
    {% endif %}
    
    
## import

Loads standard Python modules and functions into the template.

    {% import urllib.parse %}
    {% from urllib.parse import quote %}
    
    
## include

Includes the content of one template in another.

    {% include "inner.html" %}
    
To include another template by name, you must have loaded the template from a [template loader][].

[template loader]: https://github.com/etianen/moody-templates/wiki/Template-Loaders
    
 
## print

Outputs a value without any autoescaping.

    {% print '<a href="http://www.example.com">Example</a>' %}
    
Please see [[Autoescaping]] for more information.


## py

Executes an arbitrary block of Python code.

    {% py foo = "bar" %}

Multi-line code blocks are also allowed, so long as they have consistent indentation.

    {% py
        foo = "bar"
        bar = "foo"
    %}
    
It should be noted however, that large blocks of Python in your code is not encouraged, and should ideally be confined to writing tricky pieces of view logic that would otherwise be impossible to express succinctly.
    
    
## set

Sets a value in the template.

    {% set "Dave Hall" as name %}
    

## super

Includes content from a parent template.

    {% block name %}
        {% super %}
        <p>More content.</p>
    {% endblock %}
    
Please see [[Template Inheritance]] for more information.