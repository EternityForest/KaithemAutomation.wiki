# Control Stuff with Python Code

## API docs

In user code, you have access to the stable APIs, by importing `kaithem.api.\<module\>`.  Documentation
for these can be found [here](https://github.com/EternityForest/KaithemAutomation/tree/master/kaithem/src/docs/api), generated with handsdown.

## Creating a Module

Go to the modules page and create a new module.  On the module's page create an event.

[[/images/modules/modules_bar.webp|Module Bar]]

## Events

[[/images/modules/event_code.webp|Events]]

On the event page you get three boxes, setup, trigger, and action.  When the event loads, the setup code runs.  It is scoped like as if
it were code directly in a module.

The system will poll the trigger at a configurable rate.  When it becomes true, or repeatedly while true, the action runs.

The action is a function body, you must use the global keyword to set things declared in the setup.

All events and pages have access to a shared "module" object shared between everything in a module, and the "kaithem" API object
documented [here](https://github.com/EternityForest/KaithemAutomation/blob/master/kaithem/src/docs/kaithemobj.md)

## Create a web page

[[/images/modules/page_editor.webp|Events]]

Back on the same module UI, create a page.  You will see a page body, where you can place HTML, and also use [Jinja](https://jinja.palletsprojects.com/en/3.1.x/) templates to add dynamic content.

There is also a box for setup code that runs once when the page is set up, and handler code which runs every load.
In these you can provide variables to be accessed by the page template syntax.

You can select which permissions if any should be required to access the page.

## Example
If you're on V0.79.0 or later, try this code in the HTML box if a page, with the jinja2 template engine selected.

What it does is uses the default pagetemplate.j2.html that almost all Kaithem pages use.

It calls the render function of the widget to get some JS code that creates an APIWidget, which is a websocket link between frontend and backend.

It gives the backend a simple echo callback, and the frontend sends a basic test message, which should be echoed back,
to be printed in the browser console.

```html
{% extends "pagetemplate.j2.html" %}

{% block title %} {basename} {% endblock %}

{% block body %}
{{t.render("api")}}

<script>
    api.upd = (val) => console.log(val)
    api.send("MyValue")
</script>

{% endblock %}
```

And this code in the setup box:

```python
from kaithem.api.widgets import APIWidget

t = APIWidget(echo=False, id="YourWidgetID")

def f(user: str, value, connection_id: str):
    t.send_to(f"Echoing {value} from {user} on {connection_id}", connection_id)

t.attach2(f)

# This returns an HTML string to embed in a page
# which also includes /static/js/widget.js

t.render("js_var_name")
```

## Upcoming API
Starting in v0.86.2, there will be a breaking change to modernize the API.  Rather than render()ing an APIwidget to an embeddable
script, you must create an instance of the APIWidget class using the widgets ID(found as widget.uuid)

```html
<script type="module">
   import { kaithemapi, APIWidget} from "/static/js/widget.mjs"
    let api = new APIWidget("widget_id")
    api.upd = (val) => alert(val)
    api.send("MyValue")
</script>
```