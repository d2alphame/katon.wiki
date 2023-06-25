Welcome to the katon wiki!

To substitute environment variables:
```
$env.VARIABLE_NAME
```
Example:
```
Your home directory is $env.HOME, and your path variable is $env.PATH.
```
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

