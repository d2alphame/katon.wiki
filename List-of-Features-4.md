## Escaping
To escape the `$` sign, use an extra `$` sign. For any number of consecutive `$` that needs to be escaped, add 1 extra. For example, to escape 1 dollar sign (`$`), use 2 dollar signs (`$$`). To escape 2 dollar signs (`$$`), add an extra one and use 3 (`$$$`). To escape 3 dollar signs, use 4 (`$$$$`) and so on.

The closing brace also needs to be escaped. To escape the closing brace (`}`), use a dollar sign like this: `$}`

## Calling Perl
Perl subroutines can be called as in the following example:
```
${ localtime }
```
In the above example, `localtime` will be called.


## Iterations
In a repeat block, use `$n` to get the current iteration of the `$repeat` block. For example
```
<ul>
$repeat(3) {
  <li> Item $n of 3</li>
}
</ul>