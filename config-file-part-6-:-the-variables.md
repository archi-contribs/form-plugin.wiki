# literals vs variables
Graphical objects can show up:
* **literals**: any text that doesn't start with a dollar sign
```
"value" = "this is a literal"
```
* **variables**: start with a dollar sign.
```
"value" = "$documentation"
```

# Associated Archi component
Variables allow to access information about an Archi component:
* Variables in graphical objects inside tabs or inside __static__ table lines refer to the view the form has been launch into.
* Variables in __dynamic__ table lines refer to the corresponding element or the relationship.

The supported variables are:
* Read only variables
  - **$id**: internal id of the Archi component
  - **$class**: class of the Archi component (node, business function, application process, etc ...)
  - **$name**: the name of the Archi component
* Editable variables
  - **$documentation**: the documentation of the Archi component
  - **$property:propname**: the property "__propname__" of the Archi component

* variable scope
It is possible to change the scope of a variable:
* **$view:$var**: force the access to the variable __$var__ of the view even if used in a dynamic table line
* **$model:$var**: force the access to the variable __$var__ of the model