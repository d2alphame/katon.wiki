# Welcome to the katon wiki!

Katon makes a distinction between source files and template files. Source files are simply text files.

Variables, macros, and namespaces follow the same naming rules as variables do in perl. in katon have the same rules as they do in perl. That is, they are made up of any combination of letters (upper case and lower case), numbers, and underscores and must not begin with a number. In regex form, that means variable names must match
```
[a-zA-Z_][a-zA-Z0-9_]*
```

## To substitute environment variables:
```
$env.VARIABLE_NAME
```
Example:
```
Your home directory is $env.HOME, and your path variable is $env.PATH.
```

## To substitute local variables:
There are 3 ways in which to define local variables.
1. From the command line using the -v (or --variable) option. This can be used multiple times
2. In a derml configuration file. [See the syntax of derml](https://github.com/d2alphame/derml/wiki)
3. Or locally, in the file currently being parsed. Again, in derml format.

The configuration file can be specified using multiple `-c` (or `--config`) options from the commandline.


To include a file use `%include`. E.g:
```
%include "values.config"
%include "/path/to/file"
``` 
Note that files to include can also be specified on the command line. 

Use a single dollar sign to substitute a single variable
```
$normal_var
```
Use dollar sign with braces to call Perl code
```
${ localtime() }
```

Use `$local.variable_name` to substitute a value from the current file.

### Summary
Sources of variable values and how to substitute them are:
+ `$env.variable_name`: Get a value from environment variable
+ `$local.variable_name`: Get a value from the local file
+ `$cmd.variable_name`: Get a value from command line options. Use multiple `-v` or `--var` to pass in variables from the command line

`$wrap (./path/to/file){... =}` Wraps a section of text with the content of another file. In the other file, use $body to refer to the content of the thing being wrapped.
