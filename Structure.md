#Structure

Aura uses a file structure for all aspects, rather than a database.  This makes the system easier to modify and build on.

##File Structure
###Root
The root of the project contains all sub-directories, as well as *index.php* which points users to their respective location in the application.

####css
The *css* directory contains main.css, which contains all CSS used in the application at this time.

####js
The *js* directory contains all JavaScript files used in the application (currently only jquery).  It is recommended to keep all .js files used in the application stored within the *js* folder, rather making reference calls, as this eliminates issues of internet connectivity failing.

####modules
The *modules* directory contains all modules for the application.

####new
The *new* directory is the location used for the creation of new tags.  (i.e., *localhost/Aura/new* takes the user to the page to create new tags)
#####index.php
This is the main page, and is the only part of the tag creation process that the user directly interacts with.

#####items.json
*items.json* contains the list of all templates in use in the system.  Templates must be explicitly enabled by the administrator.  The format is as follows.

~~~~
{
  "items": {
    "item a": "itema.json",
    "item b": "itemb.json"
  }
}
~~~~

In the example above, *itema.json* refers to the template used for Item A.  Item A is the name that will appear in the dropdown box.

####results
The *index.php* file in the results directory is the start-point for lookup of a tag.  Users can click recently entered tags or scan a tag.

#####data
the *data* directory contains all tags in the form of JSON files.  Filenames are randomly generated 15-digit strings.

#####result
The *result* directory is the user end-point for displaying a tag's data.  *index.php* generates the final display product based on the JSON tag files.

####scripts
*scripts* contains custom scripts outside PHP, including javascript.

####templates
*templates* contains all the template files used by Aura.  As distributed, the templates are a git submodule.

All templates are written in JSON.  For further assistance, read the templating guide on the Aura wiki.

