# User Plugins(0.80.0+ only)

Sometimes you might want to create content without going through the web UI, in pure code.

For this we have the plugin system.  Modules in ~/kaithem/plugins are loaded in early boot automatically.

Let's try making one!

## Code
Create a file `~/kaithem/plugins/my_plugin/__init__.py`

This code registers a web handler function for any URL path under /plugin_test.

For a real plugin, choose something very unique that won't conflict with anything.

```python

import os
import kaithem.api.web as webapi

tp = os.path.join(os.path.dirname(__file__), "template.j2.html")


def handle_page(*path, **kw):
    return webapi.render_jinja_template(tp, path=path, kw=kw)


webapi.add_simple_cherrypy_handler("plugin_test", permissions="", handler=handle_page)
```

Now create a template file `~/kaithem/plugins/my_plugin/template.j2.html`

```jinja2
{% extends "pagetemplate.j2.html" %}

{% block title %}Title Here{% endblock %}

{% block body %}
<main>
    <section class="window paper">
        <h2>Path</h2>

        {% for i in path %}
        <p>{{i}}</p>
        {% endfor %}

        <h2>URL Params</h2>
        <p>{{kw}}</p>

    </section>
</main>
{% endblock %}
```

## Try It!

Now let's visit

`http://localhost:8002/plugin_test/some/random/stuff?foo=bar`

## Actually Doing Stuff

These are just bare python modules, and they load before any modules or events.  To actually do something,
you mostly interact via the message bus and the tag points.


### Interacting with Chandler(0.80.0+ only)

To enable loose coupling, the APIs for interacting with chandler are intentionally very simple.

You can add commands to the logic editor, trigger events and shortcut codes, and that's about it.

Commands are just Python functions. Introspection is used to detect the number of params.


```python

import kaithem.api.chandler as chandlerapi


def foo_command(x: str):
    """
    This docstring shows up in the logic editor
    """
    print(x)

    # Trigger an event in every scene
    chandlerapi.trigger_event(x)

    # Jump to any cue that has the shortcut
    chandlerapi.shortcut(x)
    return True


chandlerapi.add_command("foo_command", foo_command)

```