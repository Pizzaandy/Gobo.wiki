Gobo focuses on readability, consistent formatting, and reducing Git diffs. The code style is designed with these goals in mind.

## The basics
- 90 characters per line (if possible)
- 4 space indentation
- [1TBS](https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS_(OTBS)) brace style
- Semicolons at the end of:
	- Assignments
	- Function calls
	- Increment/decrement statements (i.e. `x++`)
	- Control flow statements (i.e. `return`, `throw`, etc.)

## Control flow structures
Control flow structures like `if`, `with` and `repeat` are always formatted with parentheses and braces:
```js
// before
if true return

// after
if (true) {
    return;
}
```

## Empty lines
Gobo attempts to preserve empty lines between statements, following these rules:
- Multiple empty lines are collapsed into a single empty line.
- Empty lines at the start and end of blocks (and whole files) are removed.
- Files always end with a single newline.
- Top-level functions and static functions in a constructor are always surrounded by empty lines.


Gobo currently enforces Unix line endings (`\n`), but this is subject to change.

## Line wrapping
By default, Gobo attempts to print expressions and statements in a single line if they fit. This goes for function calls, structs, arrays, and comma-separated `var`/`static`/`globalvar` declarations.  Blocks are never printed on a single line unless they are empty.

If a list of items is too long to fit in a single line, each item is printed on its own line. The exception to this rule is function calls --- if a struct or function exists at the end of an argument list, Gobo tries to break on the final argument first:
```js
// default behavior
call(
    x______________, 
    y________________, 
    z__________________, 
    w_____________
)

// break on last argument in method()
call(x____________, y___________, method({closure: self}, function() {
    return;
}));

``` 


## Comments
Gobo tries to ensure that one space exists between a comment and its surrounding variables or keywords.
For single line comments, Gobo adds a space after `//` if one does not exist. Otherwise, Gobo does not format comment contents (JSDoc comment formatting will be considered in the future).


## Operators and Braces
GML provides alternative forms for certain symbols. Gobo standardizes these symbols according to the following table:

| Operators| Preferred Form|
| ----------- | ----------- |
| `==`, `=`, `:=`| `==` or `=` depending on context|
| `!=`, `<>` | `!=`|
| `and`, `&&` | `&&`|
| `or`, `\|\|` | `\|\|`|
| `xor`, `^^` | `^^`|
|`not`, `!` | `!`|
| `!=`, `<>` | `!=`|
| `begin`, `{` | `{`|
| `end`, `}` | `}`|
|`mod`, `%` | `%`|

## Empty arguments
In GML, empty arguments are implicitly passed to functions as `undefined`. Gobo converts these empty arguments into explicit `undefined`s to prevent accidents:
```js
// before
call(,,);

// after
call(undefined, undefined, undefined);
```

## Struct keys
Keys in GML structs can be written as identifiers (`key: 1`) or strings (`"key": 1`). 
Gobo prefers identifiers as long as the key does not contain whitespace:
```js
// before
var struct = {"key": 1, "key with spaces": 2};

// after
var struct = {key: 1, "key with spaces": 2};
```

## Redundant parentheses
Gobo removes redundant parentheses around expressions:
```js
// before
var foo = ( (((a + b))) + c );

// after
var foo = ((a + b) + c);
```
Note that this feature can sometimes change comment placement in undesirable ways. Use `// fmt-ignore` on statements where comments on redundant parentheses are needed.