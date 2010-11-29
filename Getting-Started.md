**moody-templates** is really easy to use.

## The 'Hello world' of moody templates

    import moody
    moody.render("{{test}}", test="Hello world")  # Returns "Hello World".
    
Here's a more complex template:

    TEMPLATE = """
        <h1>{{title}}</h1>
        <ul>
            {% for item in items %}
                <li>{{items}}</li>
            {% endfor %}
        </ul>
    """
    moody.render(TEMPLATE, title="Hello world", items=["foo", "bar"])
    
The above template would be rendered as:

    <h1>Hell world</h1>
    <ul>
    
            <li>foo</li>
            
            <li>bar</li>
            
    </ul>