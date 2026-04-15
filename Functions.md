## Syntax
a function is declared with the keyword fun followed by a parameter list consisting of a parameter and it's type and finally, a body

```fs
fun parameterName(parameterType) parameterName(parameterType) -> body;

//example function
fun x(num) y(num) -> x + y
```
## First class
Functions are first class meaning they can be directly assigned to a variable using a [binding](Bindings)
```fs
let add = fun x(num) y(num) -> x + y
```
## Function Calls
To call a function you write the variable name followed by arguments separated by spaces
```
let add = fun x(num) y(num) -> x + y;
add 2 3
```
## Partial Application
