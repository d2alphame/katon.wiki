## ***$local***
Use `$local` to substitute variables and expand macros that have been declared in the current file. If, for example a variable was declared like this in the current file:
```
$let name = Deji Adegbite
```
It can be substituted within that file like this:
```
Welcome $local.name!
```
For macros, remember to pass parameters in parentheses. Use empty parentheses if the macro does not accept parameters.
```
$macro mac {
  This is a macro
  It will be expanded upon substitution
}
```
To expand the macro, use `$local` like this:
```
Guess what? $local.macro()
```
Again, note the empty parentheses. Or if the macro takes parameters as defined below,
```
$macro counter 3 {
  This macro takes three parameters. They are $1, $2, and $3
}

```
The macro accesses its parameters with `$1`, `$2`, `$3`, ... `$9`. Call the macro using `$local`:
```
The first 3 are spelled $local.macro(one, two, three)
```