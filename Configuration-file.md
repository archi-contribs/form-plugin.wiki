# Configuration file name and localisation
The plugin uses a configuration file that describes its behaviour. This configuration file name and location is actually hardcoded. It is called **org.archicontribs.form.conf** and should be located in the following foder : 
* Archi's **plugins** folder, next to the jar file when Archi is ran from its exe file
* the Eclipse **workspace** when Archi is run from Ecipse


# File content
The **org.archicontribs.form.conf** is a **JSON** file that fully describes the behaviour of the plugin.

The JSON schema is :
```json
{
    "$schema": "http://json-schema.org/draft-04/schema#",
    "description": "Schema for the Archi form plugin's configuration file",
    "properties": {
        "org.archicontribs.form": {
            "description": "List of the forms",
            "items": {
                "properties": {
                    "name": {
                        "description": "Name of the form",
                        "type": "string"
                    },
                    "background": {
                        "description": "RGB values to define the background color of the form windows",
                        "pattern": "\\d{1,3}, *\\d{1,3}, *\\d{1,3}",
                        "type": "string"
                    },
                    "height": {
                        "default": 600,
                        "description": "Height of the form window in pixels",
                        "type": "integer",
                        "minimum": 0
                    },
                    "width": {
                        "default": 850,
                        "description": "Width of the form window in pixels",
                        "type": "integer",
                        "minimum": 0
                    },
                    "spacing": {
                        "default": 4,
                        "description": "Spacing between graphical objects in the form window in pixels",
                        "type": "integer",
                        "minimum": 0
                    },
                    "tabs": {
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
                                    "pattern": "\\d{1,3}, *\\d{1,3}, *\\d{1,3}",
                                    "default": "240, 240, 240",
                                    "type": "string"
                                },
                                "objects": {
                                    "description": "List of the graphical objects to create in the tab",
                                    "items": {
                                        "properties": {
                                            "class": {
                                                "description": "Class of the graphical object",
                                                "enum": ["label", "table", "text"],
                                                "type": "string"
                                            },
                                            "background": {
                                                "description": "RGB values to define the background color of the graphical object",
                                                "pattern": "\\d{1,3}, *\\d{1,3}, *\\d{1,3}",
                                                "default": "240, 240, 240",
                                                "type": "string"
                                            },
                                            "foreground": {
                                                "description": "RGB values to define the foreground color of the graphical object",
                                                "pattern": "\\d{1,3}, *\\d{1,3}, *\\d{1,3}",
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
                                            "type": "integer",
                                            "minimum": 0
                                            },
                                            "y": {
                                                "default": 0,
                                                "description": "The vertical location of the graphical object on the tab in pixels",
                                                "type": "integer",
                                                "minimum": 0
                                            },
                                            "width": {
                                                "description": "Width of the graphical object in pixels",
                                                "type": "integer",
                                                "minimum": 0
                                            },
                                            "height": {
                                                "description": "Height of the graphical object in pixels",
                                                "type": "integer",
                                                "minimum": 0
                                            },
                                            "value": {
                                                "description": "The text content of the graphical object when class is label or text (can be a variable)",
                                                "default": "",
                                                "type": "string"
                                            },
                                            "columns": {
                                                "description": "List of the columns of the graphical object when the class is table",
                                                "items": {
                                                    "properties": {
                                                        "class": {
                                                            "description": "Class of the cells in table column",
                                                            "enum": ["check", "combo", "label", "text"],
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
                                                            "type": "integer",
                                                            "minimum": 0
                                                        },
                                                        "excelcellcolumn": {
                                                            "description": "Excel column where to export table column content",
                                                            "type": "string"
                                                        },
                                                        "excelcelltype": {
                                                            "description": "Type of the Excel cells when data is exported",
                                                            "enum": ["blank", "boolean", "formula", "numeric", "string"],
                                                            "type": "string"
                                                        },
                                                        "exceldefault": {
                                                            "description": "Value to insert in Excel cell in case table value is empty",
                                                            "enum": ["blank", "zero"],
                                                            "type": "string"
                                                        },
                                                    }
                                                },
                                                "required": [ "class" ],
                                                "type": "array"
                                            },
                                            "lines": {
                                                "items": {
                                                    "properties": {
                                                        "category": {
                                                            "description": "Category of the lines to insert in the table",
                                                            "enum": ["static", "dynamic"],
                                                            "type": "string"
                                                        },
                                                        "values": {
                                                            "description": "Values of each cell",
                                                            "type": "array"
                                                        },
                                                        "filter": {
                                                            "properties": {
                                                                "genre": {
                                                                    "description": "genre of the filter",
                                                                    "enum": [ "OR", "AND" ],
                                                                    "default": "AND",
                                                                    "type": "string"
                                                                },
                                                                "tests": {
                                                                    "items" : {
                                                                        "properties": {
                                                                            "attibute": {
                                                                                "description": "value to test (can be a variable)",
                                                                                "type": "string"
                                                                            },
                                                                            "operation": {
                                                                                "description": "Operation of the test",
                                                                                "enum": [ "exists", "equals", "iequals", "matches" ],
                                                                                "type": "string"
                                                                            },
                                                                            "value": {
                                                                                "type": "string"
                                                                            },
                                                                        },
                                                                        "required": [ "attribute", "operation" ],
                                                                        "type": "object"
                                                                    },
                                                                    "type": "array"
                                                                }
                                                            },
                                                            "type": "object"
                                                        }
                                                    }
                                                },
                                                "type": "array",
                                                "required": [ "category", "values" ]
                                            },
                                            "excelsheet": {
                                                "description": "Name of the Excel sheet to export to",
                                                "type": "string"
                                            },
                                            "excelcell": {
                                                "description": "Excell Cell reference when the class is label or text",
                                                "default": 0,
                                                "type": "integer",
                                                "minimum": 0
                                            },
                                            "excelfirstline": {
                                                "description": "Number of the first Excel row when the class is table",
                                                "default": 0,
                                                "type": "integer",
                                                "minimum": 0
                                            }
                                        },
                                        "type": "object",
                                        "required": [ "class" ]
                                    },
                                    "type": "array"
                                }
                            }
                        },
                        "type": "array"
                    }
                },
                "type": "object",
                "required": [ "name" ]
            },
            "type": "array"
        },
    },
    "required": [ "org.archicontribs.form" ],
    "type": "object"
}
```
The forms can then be accessed using a right click on any view of any Archi model.
![archi_form_menu](https://cloud.githubusercontent.com/assets/9281982/20688290/8d437f74-b5c0-11e6-9218-5430c1dd93a6.png)