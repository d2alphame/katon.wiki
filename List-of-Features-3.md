## ***$wrap***
Use `$wrap` to wrap some content with content from another file or macro. In the wrapper (file or macro), refer to the wrapped content with `$content`. For example
```
$wrap(path/to/file.ext) {
  This body of text will be surrounded by the content of another file
}
```
In the wrapper file, refer to the wrapped content:
```
Some body of text. The following text will be surrounded with this.
$content
Enjoy katon!
```
