# Variables
## Literals vs variables
Graphical objects can show up:
* **literals**: any text that doesn't start with a dollar sign. As any string in JSON, they must also be enclosed with quotes. They are typically used in "text" property of the label controls, or "default" property of other controls.
```
"this is a literal"
```
* **variables**: start with a dollar sign and are enclosed with curly braces and can be nested. As any string in JSON, they must also be enclosed with quotes.
```
"${class}"
"${view:documentation}"
"${model:name}"
"${property:documentation_${model:property:language}}"
```
* mix
It is possible to mix literals and variable in read-only controls like labels
```
"Test form for ${class} \"${name}\""
```

## Use of variables
Variables can be used in all the controls (label, text, combo, check, table) to access information about the Archi component that the form refers to. The following variables can be used:
* **${class}** [read only] class of the component
* **${name}** [read/write] name of the component
* **${documentation}** [read/write] documentation of the component
* **${property:xxxxx}** [read/write] property xxxxx of the component

## Variables scope
It is also possible to access information about a parent of the Archi component that the form refers by adding the following prefix:
* **view:** when the Archi component is a graphical object (box or connection), then it is possible to access information about the view containing this graphical object
* **model:** it is possible to access information about the model that contains the Archi component.
* **source:** it is possible to refer to the source of a relationship
* **target:** or to its target

## Variables values
The variables values are set using information from the corresponding Archi component. Nevertheless, it is possible to change the variable behaviour when reading or writing value. This is usually used in conjunction with Archi properties:
* **default**: this property allows to set a default value when the corresponding Archi component's information is not set or has got an empty value.
* **forceDefault**: force the default value, even if the corresponding Archi component's information is set and has got a non empty value.
* **whenEmpty**: indicates whet to do when the value to store in the corresponding Archi component is empty:
  * **ignore**: do not save the Archi property and leave the component untouched: If the Archi property was existing, is keeps its value. If the Archi property did not exist, it is not created.
  * **create**: creates the Archi property with an empty value
  * **delete**: If the Archi property was existing, deletes it.