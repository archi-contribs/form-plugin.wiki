# The tabs
Each form is compound of tabs (at lease one) that will show up the graphical objects.

Each tab might have the following properties (case insensitive):
* **name** [string]: name of the tab (default: "(no name)")
* **background** [string]: color of the form window backgroung in RGB comma separated format (default: "240, 240, 240")
* **tooltip** [string]: text shown up when you hover the object with your mouse
* **objects** [array]: list of the graphical objects to show up

# Example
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