The most convenient way to use moody-templates is to create a directory and load template files from there.

```python
loader = moody.make_loader("/path/to/your/templates")
```
    
Rendering a template from a loader is easy.

```python
loader.render("template.txt", param="foo", other_param="bar")
```

The template loader caches all compiled templates, so it's nice and fast.

Make sure that directories are separated using a forward slash '/', even on Windows.

    
## Multiple template directories

If you're using a set of third-party templates, and want to override some of them, then you can define a template loader with multiple arguments.

```python
loader = moody.loader(
    "/path/to/your/templates",
    "/path/to/third/party/templates"
)
```
    
This loader will try loading templates from your template directory first, falling back to the third-party templates. To overrde a third-party template, simply create your a template of your own with the same filename.

Overriding a third party template entirely is often overkill. Instead, you can create a template that extends a third-party template using template inheritance.

```html
{% extends __super__ %}

{% block name %}Hello world{% endblock %}
```
    
Rather than overriding the entire third-party template, this new template will simply override a single block. For more information, please see [[Template Inheritance]].


## Specifying fallback templates

You can give template loaders a list of possible templates to render, and they will render the first one that exists.

```python
loader.render("template.html", "fallback.html", param1="foo", param2="bar")
```
    
If none of the named templates exist, then a TemplateNameError will be raised.
    
    
## Autoescaping

If the template you load ends in '.html', '.htm', '.xhtml' or '.xml' , then it will be loaded with autoescaping enabled. This means that any template variables will be escaped before rendering.

Please see [[Autoescaping]] for more information.


## Using the debug loader

Because the template loader caches all your template files in memory, it can be a bit of a pain to keep reloading your development server each time your make a template change. To get around it, you can develop your site using the moody-templates debug loader:

```python
loader = moody.loader(
    "/path/to/your/templates",
    "/path/to/third/party/templates",
    loader_cls = moody.DebugLoader
)
```

The debug loader will reload your templates on every call to render(). It won't be as fast as the production template loader, but it's a great way to develop your application.