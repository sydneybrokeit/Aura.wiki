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
~~~~

###Supported Fields
Aura supports text, number, textarea, date, checkbox, and radio fields.

####Text Fields
Text fields are single-line text boxes, suitable for manufacturer or serial number inputs.

####Number Fields
Number fields are single-line text boxes that will only accept a numeric value, suitable for number of a type of port or number of power supplies.

####Textarea Fields
Textarea fields are multi-line text boxes, suitable for explanations or product notes.

####Date Fields
Date fields are single-line fields for storing the testing date of an item.  The date field within the master template is automatically populated.

####Checkbox Fields
Checkbox fields are selection fields suitable for a binary response to one or more questions (ex., "Does the unit have Power over Ethernet" and "Does the unit have Gigabit Ethernet")

####Radio fields
Radio fields are selection fields that only allow one selection to be active at a time.  These are suitable for an array of options where only one can be chosen (ex., Tested, Untestable, For Parts)

#####Using Radio Fields
Radio fields are the most complex item in Aura, using nested JSON.

~~~~
"radio name": {
  "type": "radio",
  "options": [
    "First Option",
    "Second Option",
    "Third Option"
  ]
}
~~~~

*radio name*, in the example above, will be the name that appears in the grouping of the options.  Options for the radio buttons appear in the array described in *options*.

######Reason Text
Radio fields support "reason" text boxes, suitable for explanation of certain conditions of an item or specifying version numbers when choosing among multiple OS options.

To create reason text, insert a set of *reason* fields after the *options* array, as in the following example.

~~~~
"radio name": {
  "type": "radio",
  "options": [
    "First Option",
    "Second Option",
    "Third Option"
  ],
  "reason": [
    "First Option",
    "Third Option"
  ]
}
~~~~

In this example, if either *First Option* or *Third Option* are selected by the user, a text box will appear so that the user is able to elaborate on the option.

##Advanced Templating
###Tooltips
Aura supports displaying hovering tooltips for each field.

To create tooltips, add the following before the definition of the fields:

~~~~
"tooltips": {
  "Field_A": "This is Field A.  Describe Field A.",
  "Field_B": "This is Field B.  What is it for?",
  "Field_D": "This is Field D.  You only have to define tooltips if you want it for that particular field."
}
~~~~

Please note that spaces in the tooltip field names must be replaced with underscores (ex. "Field A" becomes "Field_A").

In the above example, Fields A, B, and D will have tooltips appear when the user hovers over them, with each tooltip displaying the text specified for that field.

###Inheritance
Some items are simply slight variations or additions on an existing type (e.g., a certain vendor of network switch may simply require an extra field over the standard switch template for firmware versioning).

Aura supports this using inheritance.  When using inheritance, the template from which an item inherits will display all fields in addition to the fields specified.  Inheritance in Aura is currently "all or nothing", meaning that there is no way to replace a field from an inherited template.

To use inheritance in a template, insert the follow key-value pair into the *meta* section of a template:

~~~~
"inherit": "superitem.json"
~~~~

In this instance, *superitem.json* is the template you wish to inherit from.  All fields in *superitem.json* will be displayed in any template containing the above line in *meta*.
