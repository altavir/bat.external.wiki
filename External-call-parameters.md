The calls between nodes or between different languages should contain two components: the name of the task to call and a list of parameters. Each of parameter has a role (string), a type (either language type or string). Currently following parameter types should be supported by any implementation:

* **Tree**: a value tree containing string keys and primitive values. The values could be numbers, strings and booleans (*consider adding dates*).

* **Function**: a (number) -> number function

* **NFunction**: a (Array<number>) -> number function optionally containing a list of names for input parameters

* **VectorFunction**: a (Array<number>) -> Array<number>function optionally containing a list of names for input and output parameters

* **Matrix**: a 2D number array (*consider adding names*)