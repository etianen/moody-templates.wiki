**moody-templates** ships with a comprehensive set of built-in tags.


## {% block %} tag

The {% block %} tag defines an inheritable chunk of template.

    {% block name %}Hello world{% endblock %}
    
Please see [[Template Inheritance]] for more information.


## {% extends %} tag

The {% extends %} tag allows a template to inherit layout from a parent template.

    {% extends "parent-template.html" %}
    
Please see [[Template Inheritance]] for more information.


## {% for %} tag

The {% for %} tag works just like a normal Python 'for' statement.

    {% for item in list %}
        {{item}}
    {% endfor %}
    
You can also expand lists into variables, like so:

    {% for key, value in mapping.items %}
        {{key}}: {{value}}
    {% endfor %}


## {% if %} tag

The {% if %} tag works just like a normal Python 'if' statement.

    {% if name == "Dave" %}
        Hello Dave
    {% elif name == "world" %}
        Hello world
    {% else %}
        Who are you?
    {% endif %}
    
    
## {% import %} tag

The {% import %} tag works just like a normal Python 'import' statement.

    {% import moody %}
    {% from moody import render %}
    
    
## {% include %} tag

The {% include %} tag allows you to include one template in another.

    {% include "inner.html" %}
    
To include a template by name, you must have loaded the template from a [template loader][].

[template loader]: http://github.com/etianen/wiki/template-loaders
    
 
## {% render %} tag

The {% render %} tag outputs a value without any autoescaping.

    {% render '<a href="http://www.example.com">Example</a>' %}
    
    
## {% set %} tag

The {% set %} tag sets a value in the template.

    {% set "Dave Hall" as name %}
    

## {% super %} tag

The {% super %} tag includes content from a parent template block into this one.

    {% block name %}
        {% super %}
        <p>More content.</p>
    {% endblock %}
    
Please see [[Template Inheritance]] for more information.