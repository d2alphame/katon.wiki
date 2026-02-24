## ***$wrap***
Use `$wrap` to wrap some content with content from another file or macro. In the wrapper (file or macro), refer to the wrapped content with `$content`. For example
```
This is some text.
$wrap(path/to/file.ext) {
  This will be wrapped
}
This is more text
```
In the wrapper file, refer to the wrapped content:
```
This is the wrapper.
$content
Enjoy katon!
```
The above will output:
```
This is some text.
This is the wrapper.
This will be wrapped 
Enjoy katon!
This is more text
```
Content can also be wrapped with a macro. For example, define the wrapper macro:
```
$macro wrap {
  Next line is the wrapped content:
  $content
  more wrapper lines
}
```
And here's some text to be wrapped:
```
The following will be wrapped
$wrap($local.wrap()) {
  This will be wrapped
}
More lines of text
```
The above example will result in:
```
The following will be wrapped
Next line is the wrapped content:
This will be wrapped
more wrapper lines
More lines of text
```

## ***$include***
Inlines the content of another file or macro into the current file. For example in fileA you could have
```
From file A
$include(./fileB)
```
and in fileB
```
From file B
```
then the output would be
```
From file A
From file B
```
It should be noted that macros can also be included.

## **$repeat**
Repeats text a given number of times.
```
$repeat(3){ Hip, hip, hoorah! }
```
That results in
```
Hip, hip, hoorah! Hip, hip, hoorah! Hip, hip, hoorah! 
```
The current iteration can be referenced with `$n`
```
<ul>
$repeat(3){ <li> item $n of 3 </li> }
</ul>
```