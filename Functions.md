## Syntax
a function is declared with the keyword fun followed by a parameter list consisting of a parameter and it's [type](Literals) and finally, a body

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
```fs
let result = add 2 3
//value of result is 5 
```
Note that any adjacent expressions will be treated as a call. If a call is not intended, the expressions can be separated with a semicolon. In practice this means most expressions will be followed by a semi colon
```fs
let number = 2;
let results = add number 3
//value of result is 5 
```
## Partial Application
if a function is only passed some of it's arguments it will return a new function expecting the remaining arguments. This is referred to as currying and enables partial application
```fs
let add2 = add 3;
let result = add2 3
//value of result is 5 

