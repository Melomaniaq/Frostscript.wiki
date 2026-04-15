# Bindings
Bindings are used to declair variables. There are 2 types of bindings in Frostcript

## Let
Creates a immutable variable.
```fs 
let x = false

// attempting to assign a value to an immutable variable will cause an error
x = true 
```
## Var
Creates a mutable variable.
```cs 
var x = false

// value of x is set to true
x = true
 
```
# Strongly Typed
Frostscript variables are strongly typed, meaning they cannot be assigned a value of a different type
```cs
var x = 2

//valid
x = 3

//error
x = "hello"
```
# Shadowing

However, frostscript does support variable shadowing
```fs
let x = "hello"
let x = 2
```
in this instance the variable is replaced with a new value and will hide the previous value. The original variable is unaffected