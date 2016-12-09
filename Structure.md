#Structure

Aura uses a file structure for all aspects, rather than a database.  This makes the system easier to modify and build on.

##File Structure
###Root
The root of the project contains all sub-directories, as well as *index.php* which points users to their respective location in the application.

####css
The css directory contains main.css, which contains all CSS used in the application at this time.

####js
The js directory contains all JavaScript files used in the application (currently only jquery).  It is recommended to keep all .js files used in the application stored within the js folder, rather making reference calls, as this eliminates issues of internet connectivity failing.

####modules
The modules directory contains all modules for the application.

####new
The new directory is the location used for the creation of new tags.  (i.e., localhost/Aura/new takes the user to the page to create new tags)
#####index.php
This is the main page, and is the only part of the tag creation process that the user directly interacts with.

#####items.json
*items.json* contains the list of all templates in use in the system.  Templates must be explicitly enabled by the administrator.  The formate is as follows.

~~~~
{
  "items": {
    "item a": "itema.json",
    "item b": "itemb.json"
  }
}
~~~~

In the example above, itema.json refers to the template used for Item A.  Item A is the name that will appear in the dropdown box.
