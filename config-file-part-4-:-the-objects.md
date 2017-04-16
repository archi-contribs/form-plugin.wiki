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
* **regexp** [string]: (for text fields only) allow to specify a regexp that will change the foreground color of the text: red if the regexp is not matched, green if the regexp is matched.
* **value** [string]: literal string or variable to link to to the object (cf. [config file part 6 : the variables](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-6-%3A-the-variables)
* **values** [array]: list of valid values for combo and check objects.

For example, the following configuration file will create a 800x400 form called "Form test" that has got two tabs:
- the first one called "General" and yellow colored
- the second one called "Hardware" and cyan colored
The general tab contains 6 objects:
- 3 labels
- 1 check button that updates the view property "delivered"
- 1 combo field that updates the view property "client"
- 1 text field that updates the view property "project ID"
```json
{
  "org.archicontribs.form": [
    {
      "name": "test",
      "width": 1400,
      "height": 600,
      "spacing": 4,
      "background": "250, 250, 250",
      "tabs": [
        {
          "name": "General",
          "background": "254, 254, 226",
          "objects": [
            {
              "class": "label",
              "x": 5,
              "y": 31,
              "width": 95,
              "value": "Delivered :"
            },
            {
              "class": "check",
              "x": 100,
              "y": 30,
              "value": "$property:project type",
              "values": ["yes", "no"]
            },
            {
              "class": "label",
              "x": 5,
              "y": 61,
              "width": 95,
              "value": "client :"
            },
            {
              "class": "combo",
              "x": 100,
              "y": 60,
              "value": "$property:client",
              "values": ["client 1", "client 2", "client 3", "client 4"],
              "tooltip": "Who is the client ?"
            },
            {
              "class": "label",
              "x": 5,
              "y": 91,
              "width": 95,
              "value": "Project ID :"
            },
            {
              "class": "text",
              "x": 100,
              "y": 90,
              "width": 100,
              "value": "$property:project ID",
              "regexp": "P\\d{5}"
            }
          ]
        },
        {
          "name": "Mat - Architecture",
          "background": "254, 254, 226",
          "objects": []
        }
      ]
    }
  ]
}
```