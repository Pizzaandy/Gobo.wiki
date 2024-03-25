Gobo focuses on readability, consistent formatting, and reducing Git diffs. The code style is designed with these goals in mind.

## The basics
- 90 characters per line (by default)
- Tab indentation (by default)
- [1TBS](https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS_(OTBS)) brace style
- Semicolons at the end of:
	- Assignments
	- Function calls
	- Increment/decrement statements (i.e. `x++`)
	- Control flow statements (i.e. `return`, `throw`, etc.)
    - Expression statements (any expression that is not part of a statement)

```js
// semicolon behavior
x = 123;
call();
x++;
--y;
foo;
```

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
- Top-level functions and static functions are always surrounded by empty lines.


Gobo enforces LF line endings (`\n`).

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
_Warning: This behavior is subject to change!_

Gobo tries to ensure that one space exists between a comment and its surrounding variables or keywords. 

If `formatComments` is set to `true`, Gobo will modify comment contents in the following ways:
- Add one space before the first non-slash character of a single-line comment if it does not exist.
- ~~Identify and format JSDoc comments~~ (coming soon!)

## Operators and Braces
GML provides alternative forms for certain symbols. Gobo standardizes these symbols according to the following table:

| Symbol| Preferred Form|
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
In GML, empty arguments are implicitly passed to functions as `undefined`. Gobo enforces one space or newline after every comma:
```js
// before
call(,,);

// after
call(, , );
```

## Redundant parentheses
Gobo removes redundant parentheses around certain expressions:
```js
// before
var foo = ( -(((a + b))) + -(c) );

// after
var foo = -(a + b) + -c;
```

## Ignored code
Write `// fmt-ignore` above a piece of code to prevent Gobo from formatting it.
```js
// fmt-ignore
x := begin /*I like my structs this way*/ end
```
If your code ~~abuses macros~~ requires expanded macros to be valid, place the macros inside a block starting with `// fmt-ignore` to preserve them. 

Note that the ignored code must still be valid GML.
```js
// fmt-ignore
{
    ABUSE_MACROS 
    IN_THIS
    BLOCK
}

OTHERWISE_I_WILL;
ADD_SEMICOLONS;

// fmt-ignore
{
    // Won't work!
    invalid_syntax(
}
```