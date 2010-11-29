**moody-templates** is really easy to use.

    import moody
    moody.render("{{test}}", test="Hello world")  # Returns "Hello World".
    
A template consists of a simple string containing a number of tags and variables. Here's a more complex template to show you what this means.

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