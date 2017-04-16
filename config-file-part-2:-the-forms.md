The configuration file starts with a "org.archicontribs.form" array that describe the forms to create. Each form can be parameterized using the following properties (case insensitive):
* **Name** [string]: name of the form. This property is mandatory.
* **width** [integer]: width (in pixels) of the form window (default: 850)
* **height** [integer]: height (in pixels) of the form window (default: 600)
* **background** [string]: color of the form window backgroung in RGB comma separated format (default: "240, 240, 240")
* **spacing** [integer]: space in pixels between the form border and the graphical objects in the form window (default: 4)
* **tabs** [array]: list of the tabs to create

As an exemple, the following file creates two empty forms called "Form test 1" and "Form test 2":
```json
{
    "org.archicontribs.form": [
        {
            "name": "Form test 1",
            "width": 800,
            "height": 600,
            "spacing": 4,
            "background": "255, 255, 255",
            "tabs": []
        },
        {
            "name": "Form test 2",
            "width": 500,
            "height": 200,
            "spacing": 2,
            "background": "200, 200, 200",
            "tabs": []
        }
    ]
}
```