#Templating

Templating in Aura uses standard JSON files.

## Basic Templates

The most basic templates require both *meta* and *fields* sets.

~~~~
{
  "meta": {
    "template_name": "Example",
    "category": "None"
  }

  "fields": {
    "Field A": "text",
    "Field B": "number",
    "Field C": "checkbox",
    "Radio": {
      "type": "radio",
      "options": [
        "Option A",
        "Option B",
        "Option C"
      ]
    },
    "Date": "date",
  }
}

