# File content
The configuration file contains a JSON object (so begins and ends with curly braces) that contain (case insensitive):
* **version**: [integer] must be 2 
* **org.archicontribs.form**: [array] contains one JSON Object per form to create

# The forms
Each form can be parameterized using the following properties (case insensitive):
* **Name** [string]: name of the form. This property is mandatory and can include variables.
* **width** [integer]: width (in pixels) of the form window (default: 850)
* **height** [integer]: height (in pixels) of the form window (default: 600)
* **background** [string]: color of the form window backgroung in RGB comma separated format (default: "240, 240, 240")
* **spacing** [integer]: space in pixels between the form border and the graphical objects in the form window (default: 4)
* **buttonWidth** [integer]: width of the Ok, Cancel and Export buttons (default: 90)
* **buttonHeight** [integer]: height of the Ok, Cancel and Export buttons (default: 25)
* **buttonOk** [string]: text of the Ok button (default: "Ok")
* **buttonCancel** [string]: text of the Cancel button (default: "Cancel")
* **buttonExport** [string]: text of the Export button (default: "Export to Excel")
* **refers** [string]: indicates to which component the form refers to (default: "selected"):
  * **selected" : the form refers to any selected object in the view. In this case, the number of menu entries is limited to 5 per form.
  * **view**: the form refers to the view itself. In this case, only one menu entry is shown per form even if several objects are selected in the view.
  * **model**: the form refers to the model. In this case, only one menu entry is shown per form even if several objects are selected in the view.
* **filter** [array]: allow to filter the objects the form applies to (please refer to ["config file part 9: filters"](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-9-:-filters) for more details)
* **whenEmpty**: [string] default behaviour when the plugin is required to same an ampty value into a variable (please refer to ["config file part 6: the variables"](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-6-:-the-variables) for more details)
* **tabs** [array]: list of the tabs to create. At least, one tab must be created (please refer to ["config file part 3: the tabs"](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-3:-the-tabs) for more details)

# The Archi's component refered by the form
Please note that the form always refer to an Archi component (the whole model, a view, an element or a relationship). By default, all the variables used in the form will refer to this component (please refer to ["config file part 6: the variables"](https://github.com/archi-contribs/form-plugin/wiki/config-file-part-6-:-the-variables) for more details)

# Example
As an example, the following file creates two empty forms with the same name. The first one will apply to the view where the right-click took place, and the second one will apply to the selected objects in theview (if any):

```json
{
    "version": 2,
    "org.archicontribs.form": [
        {
            "name": "Form test for ${class) \"${name}\"",
            "width": 900,
            "height": 400,
            "spacing": 4,
            "background": "250, 250, 250",
            "refers": "view",
            "whenEmpty": "ignore",
            "tabs": []
        },
        {
            "name": "Form test for ${class) \"${name}\"",
            "width": 800,
            "height": 600,
            "spacing": 4,
            "background": "255, 255, 255",
            "refers": "selected",
            "tabs": []
        }
    ]
}
```