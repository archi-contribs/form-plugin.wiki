# Configuration file name and localisation
The plugin uses a configuration file that describes its behaviour. This configuration file name and location is actually hardcoded. It is called **org.archicontribs.form.conf** and should be located in the following foder : 
* Archi's **plugins** folder, next to the jar file when Archi is ran from its exe file
* the Eclipse **workspace** when Archi is run from Ecipse


# File content
The **org.archicontribs.form.conf** is a **JSON** file that fully describes the behaviour of the plugin.

The JSON schema is :
```javascript
{
    "$schema": "http://json-schema.org/draft-04/schema#",
    "description": "Schema for the Archi form plugin's configuration file",
    "properties": {
        type": "object",
        "org.archicontribs.form": {
            "type": "array",
            "description": "List of the forms",
            "items": {
                "type": "object",
                "properties": {
                    "name": {
                        "description": "Name of the form",
                        "type": "string"
                    },
                    "background": {
                        "description": "RGB values to define the background color of the form windows",
                        "pattern": "\d, \d, \d",
                        "type": "string"
                    },
                    "height": {
                        "default": 600,
                        "description": "Height of the form window in pixels",
                        "exclusiveMaximum": false,
                        "exclusiveMinimum": 0,
                        "type": "integer"
                    },
                    "width": {
                        "default": 850,
                        "description": "Width of the form window in pixels",
                        "exclusiveMaximum": false,
                        "exclusiveMinimum": 0,
                        "type": "integer"
                    }
                    "spacing": {
                        "default": 4,
                        "description": "Spacing between graphical objects in the form window in pixels",
                        "exclusiveMaximum": false,
                        "Minimum": 0,
                        "type": "integer"
                    },
                    "tabs": {
                        "type": "array",
                        "description": "List of tabs to create in the form window",
                        "items": {
                            "type": "object",
                            "properties": {
                                "name": {
                                    "description": "Name of the tab",
                                    "default": "(no name)",
                                    "type": "string"
                                },
                                "background": {
                                    "description": "RGB values to define the background color of the tab",
                                    "pattern": "\d, \d, \d",
                                    "default": "240, 240, 240",
                                    "type": "string"
                                },
                                "objects": {
                                    "description": "List of the graphical objects to create in the tab",
                                    "type": "array",
                                    "items": {
                                        "properties": {
                                            "type": "object",
                                            "class": {
                                                "description": "Class of the graphical object",
                                                "oneOf": ["label", "table", "text"],
                                                "type": "string"
                                            },
                                            "background": {
                                                "description": "RGB values to define the background color of the graphical object",
                                                "pattern": "\d, \d, \d",
                                                "default": "240, 240, 240",
                                                "type": "string"
                                            },
                                            "foreground": {
                                                "description": "RGB values to define the foreground color of the graphical object",
                                                "pattern": "\d, \d, \d",
                                                "default": "0, 0, 0",
                                                "type": "string"
                                            },
                                            "tooltip": {
                                                "description": "Tooltip when the mouse stands above the graphical object",
                                                "type": "string"
                                            },
                                            "regexp": {
                                                "description": "Regexp to validate data entered in graphical objects of class text",
                                                "type": "string"
                                            },
                                            "x": {
                                                "default": 0,
                                                "description": "The horizontal location of the graphical object on the tab in pixels",
                                                "minimum": 0,
                                                "type": "integer"
                                            },
                                            "y": {
                                                "default": 0,
                                                "description": "The vertical location of the graphical object on the tab in pixels",
                                                "minimum": 0,
                                                "type": "integer"
                                            },
                                            "width": {
                                                "description": "Width of the graphical object in pixels",
                                                "exclusiveMinimum": 0,
                                                "type": "integer"
                                            },
                                            "height": {
                                                "description": "Height of the graphical object in pixels",
                                                "exclusiveMinimum": 0,
                                                "type": "integer"
                                            },
                                            "value": {
                                                "description": "The text content of the graphical object when class is label or text (can be a variable)",
                                                "default": "",
                                                "type": "string"
                                            },
                                            "columns": {
                                                "description": "List of the columns of the graphical object when the class is table",
                                                "type": "array",
                                                "items": {
                                                    "properties": {
                                                        "type": "object",
                                                        "class": {
                                                            "description": "Class of the cells in table column",
                                                            "oneOf": ["check", "combo", "label", "text"],
                                                            "type": "string"
                                                        },
                                                        "tooltip": {
                                                            "description": "Tooltip when the mouse stands above the table column",
                                                            "type": "string"
                                                        },
                                                        "regexp": {
                                                            "description": "Regexp to validate data entered in table columns of class text",
                                                            "type": "string"
                                                        },
                                                        "width": {
                                                            "description": "Width of the table column in pixels",
                                                            "minimum": 0,
                                                            "type": "integer"
                                                        },
                                                        "excelcellcolumn": {
                                                            "description": "Excel column where to export table column content",
                                                            "type": "string"
                                                        },
                                                        "excelcelltype": {
                                                            "description": "Type of the Excel cells when data is exported",
                                                            "oneOf": ["blank", "boolean", "formula", "numeric", "string"],
                                                            "type": "string"
                                                        },
                                                        "exceldefault": {
                                                            "description": "Value to insert in Excel cell in case table value is empty",
                                                            "oneOf": ["blank", "zero"],
                                                            "type": "string"
                                                        },
                                                }
                                            },
                                            "excelsheet": {
                                                "description": "Name of the Excel sheet to export to",
                                                "type": "string"
                                            },
                                            "excelcell": {
                                                "description": "Excell Cell reference when the class is label or text",
                                                "default": 0,
                                                "minimum": 0,
                                                "type": "integer"
                                            }
                                            "excelfirstline": {
                                                "description": "Number of the first Excel row when the class is table",
                                                "default": 0,
                                                "minimum": 0,
                                                "type": "integer"
                                            }
                                        },
                                        "required": [ "class" ]
                                    }
                                }
                            }
                        }
                    }
                },
                "required": [ "name" ]
            }
        }
    },
    "required": [ "org.archicontribs.form" ]
}
```


# Example
The following file will create two simple forms:
* the first one is called "Form test 1" and will create a 800x300 yellow window
* the second one is called "Form test 2" and will create a 500x200 blue window
```
{
   "org.archicontribs.form": [
      {
         "name": "Form test 1",
         "width": 800,
         "height": 300,
         "spacing": 4,
         "background": "255, 255, 204",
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
      },
      {
         "name": "Form test 2",
         "width": 500,
         "height": 200,
         "spacing": 2,
         "background": "204, 229, 255",
         "tabs": [ ]
      }
   ]
}
```
The forms can then be accessed using a right click on any view of any Archi model.
![archi_form_menu](https://cloud.githubusercontent.com/assets/9281982/20688290/8d437f74-b5c0-11e6-9218-5430c1dd93a6.png)