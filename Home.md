# Welcome to the katon wiki!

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

