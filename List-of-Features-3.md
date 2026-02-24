## ***$wrap***
Use `$wrap` to wrap some content with content from another file or macro. In the wrapper (file or macro), refer to the wrapped content with `$content`. For example
```
$wrap(path/to/file.ext) {
  This will be wrapped
}
```
In the wrapper file, refer to the wrapped content:
```
This is the wrapper.
$content
Enjoy katon!
```
The above will output:
```
This is the wrapper.
This will be wrapped 
Enjoy katon!
```