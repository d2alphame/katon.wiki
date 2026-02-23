## ***$let***  
Used for assigning to variables. This has 2 forms - single-line and block forms.  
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
Use `$local.variable_name` to access variables assigned with `$let`.  In the above examples, the variables are accessed with `$local.some_var`, `$local.var1`, `$local.var2`, and `$local.var3`

## ***$macro***  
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
Access the macro's parameters with `$1`, `$2`, `$3` ... `$9`.
Use `$local.macroname()` to access the macro. Note the parentheses. If the macro takes parameters, pass them in parentheses. The parentheses should be empty if the macro doesn't take parameters.

## ***$import***  
Creates a namespace and imports variables from an external file into the namespace. It also has a single-line form and block form. The block form makes it easier import do multiple imports. The following is an example of single-line import: 
```
$import nsp /path/to/file
```
Here's an example of the block form:
```
$import {
  some_namespace ./afile
  nsp2 another_file
}
```
Use `$use` to access imported variables. For example `$use.nsp.some_variable`. This is a variable that has been imported into the `nsp` namespace from `/path/to/file` in the example above. The others are `$use.some_namespace.another_variable` and `$use.nsp2.YetAnotherVar`. 