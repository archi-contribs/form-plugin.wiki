# File name and localisation
The configuration file is called **org.archicontribs.form.conf** and should be located in the following foder : 
* Archi's **plugins** folder, next to the jar file when Archi is ran from its exe file
* the Eclipse **workspace** when Archi is run from Ecipse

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

