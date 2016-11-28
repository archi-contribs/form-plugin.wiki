# File name and localisation
The configuration file is called **org.archicontribs.form.conf** and should be located in the following foder : 
* Archi's **plugins** folder, next to the jar file when Archi is ran from its exe file
* the Eclipse **workspace** when Archi is run from Ecipse

Please note that the plugin is is early stage and all the functionality may not work yet as expected.

# File content
## The "org.archicontribs.form" array
It is a JSON file (http://www.json.org) that must contain a root array called **"org.archicontribs.form"** that stores the forms definition : 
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
In addition to the standard properties, The **"text"** object can have the following properties :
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




"foreground": "200,200,200",
"background": "30,30,30"