***$let***  
Used for assigning a variable. This has 2 forms - single-line and block forms.  
This is an example in single-line form
```
$let some_var = This is the value of this variable
```
The block form makes it easier to assign multiple values. Here's an example:
```
$let {
  var1 = This is the first value
  var2 = "This is the second value"
  var3 = 'This is a third value'
}

```
***$macro***  
Macros are like functions. They are created with a name and arity. Here's an example
of defining a macro.
```
$macro name 3 {
  # This is a macro that takes 3 parameters
}
```
The number of parameters is optional and defaults to 0 when it's not specified.
```
$macro some_macro {
  # This macro doesn't take any parameters
}
```
