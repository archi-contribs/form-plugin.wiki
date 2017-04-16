In addition to simple graphical objects, tabs can also contain tables.

In addition of the standard properties, the table object must have the following:
* columns [array]: describe the table columns:
  * name [string]: name of the column used for the column header
  * class [string]: class of the cells in the column. Must be one of label, text, combo or check.
  * tooltip [string]: text shown up when you hover the object with your mouse (default is no tooltip if regexp is not specified, default to the regexp if specified)
  * regexp [string]: (for text columns only) allow to specify a regexp that will change the foreground color of the text: red if the regexp is not matched, green if the regexp is matched.
  * values [array]: (for combo and check only) allow to specify the valid values
* lines [array]: describe the table lines:
  * type [string]: must be "static" or "dynamic"
  * values [array]: one literal or variable per column

### static tables
Static tables are the simpler to understand : the configuration file lists, one by one, all the lines.

The following example create a table with 4 columns (one label, one combo, one check button and one text field) and 3 static lines:
```json
{
  "type": "table",
  "x": 5,
  "y": 25,
  "width": 550,
  "height": 150,
  "columns": [
    { "name": "List of actions",
      "type": "label"
    },
    { "name": "Asked",
      "type": "combo",
      "values": ["yes", "no"]
    },
    { "name": "Created",
      "type": "check",
      "values": ["yes", "no"]
    },
    { "name": "Creation date",
      "type": "text",
      "tooltip": "Please give a date (format dd/mm/yyyy)",
      "regexp": "(0[1-9]|[12][0-9]|3[01])/(0[1-9]|1[012])/20\\d\\d"
    }
  ],
  "lines": [
    { "type": "static",
      "values": ["Action 1", "$property:action1_asked", "$property:action1_created", "$property:action1_date"]
    },
    { "type": "static",
      "values": ["Action 2", "$property:action2_asked", "$property:action2_created", "$property:action2_date"]
    },
    { "type": "static",
      "values": ["Action 3", "$property:action3_asked", "$property:action3_created", "$property:action3_date"]
    }
  ]
}
```

### dynamic tables
Dynamic tables are tables where the lines are dynamically added using the elements and relationships in the view.