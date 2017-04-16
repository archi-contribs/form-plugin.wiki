Each tab contains graphical objects (at lease one) that will allow to show up (and possibly) update Achi properties.

Each object might have the following properties (case insensitive):
* class [string]: class of the graphical object (mandatory). It must be one of:
  * label: read only text string
  * text: update-able text string
  
* background [string]: color of the form window backgroung in RGB comma separated format (default: "240, 240, 240")
* objects [array]: list of the garphical objects to show up

For example, the following configuration file will create a 800x400 form called "Form test" that has got two tabs:
- the first one called "General" and yellow colored
- the second one called "Hardware" and cyan colored
```json
{
    "org.archicontribs.form": [
        {
            "name": "Form test",
            "width": 800,
            "height": 600,
            "spacing": 4,
            "background": "255, 255, 255",
            "tabs": [
                {
                    "name": "General",
                    "background": "254, 254, 226",
                    "objects": []
                },
                {
                    "name": "Hardware",
                    "background": "204, 255, 255",
                    "objects": []
                }
            ]
        }
    ]
}
```