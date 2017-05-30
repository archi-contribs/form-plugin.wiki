# Filters
Filters can be used at two locations:
* in the form definition itself (the **org.archicontribs.form** object)
* in the generated table lines (the **lines** object)

The filters are compound of:
* **tests** [array] array of individual tests
  * **attribute** [string] and literral, variable or mix
  * **value** [string] value to compare the attribute with, using the following operation.
  * **operation** [string] operation to be done on the attribute. Can be one of:
    * **exists** checks if the attribute exists (usually used in conjunction with Archi properties)
    * **equals** compares the attribute to its value (case sentitive)
    * **iequals** compares the attribute to its value (case insentitive) 
    * **matches** checks if the attribute matches the regexp given as value
* **genre** [string] Spécify how to combine the individual tests. Can be one of:
  * **OR** the test is positive if at lease one of the individual tests is positive
  * **AND** the test is positive if all the individual tests are positive