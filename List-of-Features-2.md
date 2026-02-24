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

## ***$env***
Use `$env` to substitute environment variables. Only environment variables prefixed with 'KT_' will be accessible in katon. Access the variable by its name without the 'KT_' prefix. Any environment variables not prefixed with 'KT_' will not be accessible. For example, set the following environment variable (however it's done in your environment)
```
export KT_GREETING=Hello
```
Then substitute it like this:
```
$env.GREETING world!
```

## ***$var***
Use `$var` to substitute variables that were passed in via the command line. Multiple `--var` (or `-v`) options can be passed in via the command line. Call `katon` this way:
```
katon --var "greeting=Hello" --var "salutation=Mr." -v "person=Deji"
```
Substitute like this:
```
$var.greeting, $var.salutation $var.person
```
Multiple `--var-file` can also be passed. These files would contain variable-value assignments in Derml single line assignment format. The variables in these files can also be accessed with `$var`. Pass in the variables file as in the example below:
```
katon --var-file /path/to/a/file --var-file /path/to/another/file --var-file ./yet_another_file
```

## ***$use***
This is used to substitute variables and macros that have been imported from another file. When variables are imported, they an available in a given namespace and can be accessed with `$use`. Suppose we import variables from a file into a namespace:
```
$import some_nsp /path/to/file/with/variables.var
```
Now we can substitute the variables that have been imported:
```
I've got some variable: $use.some_nsp.a_variable from a different file
```
Or expand macros that were imported
```
Expanding a macro $use.some_nsp.some_macro(param)
```