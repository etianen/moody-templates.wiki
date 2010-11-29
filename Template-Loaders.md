The most convenient way of using moody-templates is to create a directory and load template files from there.

You can load templates from this directory by creating a template loader.

    >>> loader = moody.make_loader("/path/to/your/templates")
    
Rendering a template from this directory is easy.

    >>> loader.render("template.txt", param="foo", other_param="bar")

Make sure that directories are separated using a forward slash '/', even on Windows.

    
## Multiple template directories

If you're using a set of third-party templates, and want to override some of them, then you can define a template loader with multiple arguments.

    >>> loader = moody.loader(
    ...     "/path/to/your/templates",
    ...     "/path/to/third/party/templates"
    ... )
    
