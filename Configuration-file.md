# Configuration file name and localisation
The plugin uses a configuration file that describes its behaviour. This configuration file name and location is actually hardcoded. It is called **org.archicontribs.form.conf** and should be located in the following foder : 
* Archi's **plugins** folder, next to the jar file when Archi is ran from its exe file
* the Eclipse **workspace** when Archi is run from Ecipse


# File content
The **org.archicontribs.form.conf** is a **JSON** file that fully describes the behaviour of the plugin.

It can contains several forms descriptions.

It must contain a root array called **"org.archicontribs.form"** that stores the forms definition : 
* "name": the form name
* "width": the form width in pixels (default = 850)
* "height": the form height in pixels (default = 300)
* "spacing": the default spacing between graphical components in pixel (default = 4)
* "tabs": array of tabs objects

Example : 
```
{
   "org.archicontribs.form": [
      {
         "name": "Form test 1",
         "width": 800,
         "height": 300,
         "spacing": 4,
         "tabs": [ ]
      },
      {
         "name": "Form test 2",
         "width": 500,
         "height": 200,
         "spacing": 2,
         "tabs": [ ]
      }
   ]
}
```
![archi_form_menu](https://cloud.githubusercontent.com/assets/9281982/20688290/8d437f74-b5c0-11e6-9218-5430c1dd93a6.png)

## The "tabs" array
The **"tabs"** array stores the tabs definition : 
* "name": the tab name
* "objects": the graphical objects to show up in the tab

Example : 
```
"tabs" : [
   {
      "name": "Workflow",
      "objects": [ ]
   },
   {
      "name": "Implementation",
      "objects": [ ]
   }
]
```

## The "objects" array
The **"objects"** array stores the graphical objects to show up in the tab : 
* "type": type of the object, can be one of
 * "label": shows up a read-only label
 * "text": shows up a text field
 * "combo": shows up a combo bow with a list of valid values
 * "check": shows up a check box for binary values (yes/no, true/false, black.white, ...)
 * "table": shows up a table* "x": x coordinate of the object on the tab (number of pixels from the left border)
* "y": y coordinate of the object on the tab (number of pixels from the top border)
* "width": width of the object (in pixels)
* "height": height of the object (in pixels)
* "tooltip": message to show-up in the tooltip window when the cursor is located on the object

### The "label" object
In addition to the standard properties, The **"label"** object can have the following properties :
* "text": text shown (read-only by definition) : either a standard text, either "$property:xxxxx" to show up the "xxxxx" property of the Archi view.
* "foreground": the text color, specified in RGB (ex. "0,0,0")
* "background": the background color, specified in RGB (ex. "255,255,255")

Example : 
```
{
   "type": "label",
   "x": 50,
   "y": 5,
   "width": 50,
   "height": 15,
   "text": "Application name",
   "foreground": "200,200,200",
   "background": "30,30,30"
}
```

### The "text" object
In addition to the standard properties, the **"text"** object can have the following properties :
* "text": text shown (read-write by definition) : either a standard text, either "$property:xxxxx" to show up the "xxxxx" property of the Archi view.
* "regexp": a regular expression that describe valid values (ex. "(0[1-9]|[12][0-9]|3[01])/(0[1-9]|1[012])/20\\d\d" for a date). If specified, correct values are printed in green and invalid values are printed in red. If no tooltip is explicitly provided, a standard tooltip message including the rexexp expression is generated.

Example : 
```
{
   "type": "text",
   "x": 110,
   "y": 5,
   "width": 150,
   "height": 15,
   "text": "$property:application_name",
   "tooltip": "Please begin with an uppercase",
   "regexp": "[A-Z].*"
}
```

### The "table" object
In addition to the standard properties, the **"table"** object can have the following properties : 
* "columns": array of column definitions, each of them being :
 * "name": name of the column (text on the header line)
 * "type": type of the column, can be one of : 
    * "label" : on each line, the corresponding cell will be a read-only label
    * "text" : on each line, the corresponding cell will be a read-write text
    * "combo" : on each line, the corresponding cell will be a dropdown combo with valid values
    * "check" : on each line, the corresponding cell will be a check box
 * "values": array with valid values for combo and check types (ex. ["yes", "no"]
 * "regexp": a regular expression that describe valid values (ex. "(0[1-9]|[12][0-9]|3[01])/(0[1-9]|1[012])/20\\d\d" for a date). If specified, correct values are printed in green and invalid values are printed in red. If no tooltip is explicitly provided, a standard tooltip message including the rexexp expression is generated.
* "lines": array of line definition, each of them being : 
 * "type": type of the line, can be one of : 
    * "static" when you provide manual information
    * "dynamic" when the array will be filled in with information from elements and relationships present in the view
 * "values": array of values, one for each column. The values may be either a standard text or "$property:xxxxx" that will be replaced by the xxxxx property of the view (for static lines) or the element or relationship (for dynamic lines)

Even if supported, mixing static and dynamic lines is not common as this will mean that view properties and component properties would be the same.

### Table example
Example 1 (static lines) : 
```
{
   "type": "table",
   "x": 5,
   "y": 25,
   "width": 350,
   "height": 150,
   "columns": [
       {"name": "Document",        "type": "label"},
       {"name": "Redacted",        "type": "combo",  "values": ["yes", "no"] },
       {"name": "Checked",         "type": "combo",  "values": ["yes", "no"] },
       {"name": "Presented",       "type": "check",  "values": ["yes", "no"] },
       {"name": "Validated",  	   "type": "check",  "values": ["yes", "no"] },
       {"name": "Validation date", "type": "text",   "tooltip": "Please enter a date (format dd/mm/yyyy)",  "regexp": "(0[1-9]|[12][0-9]|3[01])/(0[1-9]|1[012])/20\\d\d" }
   ],
   "lines": [
      { "type": "static",
        "values": ["Orientation letter",
                   "$property:letter_redacted",
                   "$property:letter_checked",
                   "$property:letter_presented",
                   "$property:letter_validated",
                   "$property:letter_validation_date"]
      },
      { "type": "static",
        "values": ["General Architecture Document",
                   "$property:general_doc_redacted",
                   "$property:general_doc_checked",
                   "$property:general_doc_presented",
                   "$property:general_doc_validated",
                   "$property:general_doc_validation_date"]
      },
      { "type": "static",
        "values": ["Detailed Architecture Document",
                   "$property:detailed_doc_redacted",
                   "$property:detailed_doc_checked",
                   "$property:detailed_doc_presented",
                   "$property:detailed_doc_validated",
                   "$property:detailed_doc_validation_date"]
      }
   ]
}
```

Example 2 (dynamic lines) : 
```
{
   "type": "table",
   "x": 5,
   "y": 55,
   "width": 800,
   "height": 200,
   "columns": [
      {"name": "Id",          "type": "label" },
      {"name": "Name",	      "type": "label" },
      {"name": "Type",	      "type": "label" },
      {"name": "Application", "type": "text"  },
      {"name": "Env",         "type": "text"  },
      {"name": "IP address",  "type": "text",    "values": "^(?:[0-9]{1,3}\.){3}[0-9]{1,3}$" },
      {"name": "Back-up",     "type": "check",   "values": ["yes", "no"]  },
      {"name": "Replicated",  "type": "check",   "values": ["yes", "no"]  },
      {"name": "Archived",    "type": "check",   "values": ["yes", "no"]  },
   ],
   "lines": [
	{ "type": "dynamic",
          "values": ["$id",
                     "$name",
                     "$type",
                     "$property:application",
                     "$property:env",
                     "$property:ip",
                     "$property:backup",
                     "$property:replicated",
                     "$property:archived"],
	}
   ]
}
```
![archi_form_tab](https://cloud.githubusercontent.com/assets/9281982/20688296/9046b1e6-b5c0-11e6-8933-78772c800495.png)