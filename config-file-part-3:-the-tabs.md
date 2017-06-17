# The tabs
Each form is compound of tabs (at lease one) that will show up the graphical objects.

Each tab might have the following properties (case insensitive):
* **name** [string]: name of the tab (default: "(no name)")
* **background** [string]: color of the form window background in RGB comma separated format (default: "240, 240, 240")
* **controls** [array]: list of the graphical objects to show up

# Example
The following file creates a form that applies to the view where the right-click takes place, and in this form, creates 3 tabs:
* the first one called "View Information"
* the second one called "Elements in the view"
* the third one called "Relationships in the view"
```json
{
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
                    "controls": []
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