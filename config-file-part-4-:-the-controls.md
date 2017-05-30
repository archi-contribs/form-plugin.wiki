# The controls
Each tab contains graphical objects (at lease one) that will allow to show up (and possibly) update Archi properties.

Each object might have the following properties (case insensitive):
* **class** [string]: class of the graphical object (mandatory). It must be one of:
  * **label**: read only text string
  * **text**: update-able text string
  * **combo**: list of acceptable values
  * **check**: check button to specify binary values (like true/false, yes/no, ...)
  * **table**: create a table with one line per element and relationship in the view (cf. [config file part 5 : the tables](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-5-%3A-the-tables)
* **x** [integer]: horizontal position, in pixels, of the graphical object (0 is left)
* **y** [integer]: vertical position, in pixels, of the graphical (0 is top)
* **width** [integer]: width (in pixels) of the form window (default: calculated from the content)
* **height** [integer]: height (in pixels) of the form window (default: calculated from the content)
* **background** [string]: color of the object backgroung in RGB comma separated format (default: "240, 240, 240")
* **foreground** [string]: color of the text color in the object in RGB comma separated format (default: "0, 0, 0")
* **tooltip** [string]: text shown up when you hover the object with your mouse (default is no tooltip if regexp is not specified, default to the regexp if specified)
* **regexp** [string]: (for text controls only) allow to specify a regexp that will change the foreground color of the text: red if the regexp is not matched, green if the regexp is matched.
* **text** [string]: (for label controls only)literal string to print in the control
* **values** [array]: list of valid values for combo and check objects.
* **variable** [string] (for text, combo and check controls) variable to link to to the object (cf. [config file part 6 : the variables](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-6-%3A-the-variables)
* **default** [string] (in conjunction with "variable" only) specifies the default value if the variable has got an empty value (cf. [config file part 6 : the variables](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-6-%3A-the-variables)
* **forceDefault** [boolean] (in conjunction with "variable" only) forces the default value even if the variable is not empty (cf. [config file part 6 : the variables](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-6-%3A-the-variables)
* **whenempty** [string] (in conjunction with "variable" only) specifies what to do when savingthe variable value back to the Archi component, if the variable is empty. It is usually used when the variable is an Archi property (cf. [config file part 6 : the variables](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-6-%3A-the-variables). It may be one of:
  * **ignore**: do not save the Archi property and leave the component untouched: If the Archi property was existing, is keeps its value. If the Archi property did not exist, it is not created.
  * **create**: creates the Archi property with an empty value
  * **delete**: If the Archi property was existing, deletes it.

# Example
The following file fills the tabs with label, text and combo controls:
```json
{
    "version": 2,
    "org.archicontribs.form": [
        {
            "name": "Form test for ${class} \"${name}\"",
            "refers": "view",
            "width": 900,
            "height": 400,
            "spacing": 4,
            "background": "250, 250, 250",
            "whenEmpty": "ignore",
            "tabs": [
                {
                    "name": "View information",
                    "background": "225, 225, 225",
                    "controls": [
                        {
                            "class": "label",
                            "x": 10,
                            "y": 10,
                            "width": 100,
                            "height": 20,
                            "background": "225, 225, 225",
                            "foreground": "0, 0, 0",
                            "tooltip": "Name of the Archi component",
                            "fontName": "Arial",
                            "fontSize": 12,
                            "fontBold": false,
                            "fontItalic": false,
                            "text": "Name"
                        },
                        {
                            "class": "label",
                            "x": 120,
                            "y": 10,
                            "width": 300,
                            "height": 20,
                            "background": "225, 225, 225",
                            "foreground": "250, 56, 56",
                            "tooltip": "Name of the Archi component",
                            "fontName": "Times New Roman",
                            "fontSize": 12,
                            "fontBold": true,
                            "fontItalic": false,
                            "text": "${name}"
                        },
                        {
                            "class": "label",
                            "x": 10,
                            "y": 40,
                            "width": 100,
                            "height": 20,
                            "background": "225, 225, 225",
                            "foreground": "0, 0, 0",
                            "tooltip": "Class of the Archi component",
                            "fontName": "Arial",
                            "fontSize": 12,
                            "fontBold": false,
                            "fontItalic": false,
                            "text": "Class"
                        },
                        {
                            "class": "label",
                            "x": 120,
                            "y": 40,
                            "width": 300,
                            "height": 20,
                            "background": "225, 225, 225",
                            "foreground": "250, 56, 56",
                            "tooltip": "Class of the Archi component",
                            "fontName": "Times New Roman",
                            "fontSize": 12,
                            "fontBold": true,
                            "fontItalic": false,
                            "text": "${class}"
                        },
                        {
                            "class": "label",
                            "x": 10,
                            "y": 70,
                            "width": 100,
                            "height": 20,
                            "background": "225, 225, 225",
                            "foreground": "0, 0, 0",
                            "tooltip": "What the view describes",
                            "fontName": "Arial",
                            "fontSize": 12,
                            "fontBold": false,
                            "fontItalic": false,
                            "text": "Describes"
                        },
                        {
                            "class": "combo",
                            "x": 120,
                            "y": 70,
                            "width": 200,
                            "height": 20,
                            "background": "225, 225, 225",
                            "foreground": "250, 56, 56",
                            "tooltip": "What the view describes",
                            "fontName": "Times New Roman",
                            "fontSize": 12,
                            "fontBold": true,
                            "fontItalic": false,
                            "values": ["the past", "the present", "the future"],
                            "variable": "${property:describes}",
                            "default": "the present",
                            "editable": true,
                            "whenEmpty": "delete"
                        },
                        {
                            "class": "label",
                            "x": 10,
                            "y": 100,
                            "width": 100,
                            "height": 20,
                            "background": "225, 225, 225",
                            "foreground": "0, 0, 0",
                            "tooltip": "Language",
                            "fontName": "Arial",
                            "fontSize": 12,
                            "fontBold": false,
                            "fontItalic": false,
                            "text": "Language",
                        },
                        {
                            "class": "combo",
                            "x": 120,
                            "y": 100,
                            "width": 200,
                            "height": 20,
                            "background": "225, 225, 225",
                            "foreground": "250, 56, 56",
                            "tooltip": "Language",
                            "fontName": "Times New Roman",
                            "fontSize": 12,
                            "fontBold": true,
                            "fontItalic": false,
                            "values": ["_fr", "_en"],
                            "variable": "${property:language}",
                            "default": "fr",
                            "tag": "language",
                            "editable": false,
                            "whenEmpty": "delete"
                        },
                        {
                            "class": "label",
                            "x": 10,
                            "y": 135,
                            "width": 100,
                            "height": 20,
                            "background": "0, 0, 0",
                            "foreground": "255, 255, 255",
                            "tooltip": "Comment",
                            "fontName": "Arial",
                            "fontSize": 12,
                            "fontBold": false,
                            "fontItalic": false,
                            "text": "Comment"
                        },
                        {
                            "class": "text",
                            "x": 120,
                            "y": 130,
                            "width": 750,
                            "height": 100,
                            "background": "225, 225, 225",
                            "foreground": "250, 56, 56",
                            "tooltip": "Please specify a comment",
                            "fontName": "Times New Roman",
                            "fontSize": 12,
                            "fontBold": true,
                            "fontItalic": false,
                            "variable": "${property:comment}",
                            "default": "$property:comment$[language]}",
                            "forceDefault": true,
                            "editable": false,
                            "regexp": ".*",
                            "whenEmpty": "delete"
                        }
                    ]
                },
                {
                    "name": "Elements in the view",
                    "background": "200, 200, 200",
                    "controls": []
                },
                {
                    "name": "Relationships in the view",
                    "background": "200, 200, 200",
                    "controls": []
                }
            ]
        }
    ]
}
```