# Templates

This site explains the usage of the templating engine.

## General

Templates need to be created using LaTeX. Create the document (for now) in an external program and import it. There is no syntax highlighting or verbose error messages available.

## Templating syntax

**`<<` `>>` - Placeholders**: Defines a placeholder for a string or numeric value. It will show up as a simple input field, its value will replace the placeholder. Example: `<< NAME >>`

**`<$` `$>` - Variables**: Defines a variable to be used inside expressions. The variable will show up as a single input field, but will not appear inside the document on its own. Example: `<$ HOURS $>`

**`<=` `=>` - Expressions**: Defines an expression. These do not show up as placeholders but can take values from other placeholders or variables inside the template. Insert values by prefixing them with `$`. Example: `<= $HOURS * 10 =>` will multiply the value of the placeholder (or variable) HOURS by 10 and replace the expression by this value. 

For more information about expressions see [Expressions](https://github.com/Larsg7/pdfcreator/wiki/Templates#expressions).

**`<//` `//>` - Comments**: Defines a comment which will be removed before compilation. Example: `<// This is a comment //>`

### Expressions
Expressions can be used whenever you want to change input in some way, for example to make sure that a name is written always in uppercase, or if you want to calculate some value taking other inputs into account.

The expressions string (whatever is put between `<=` and `=>`) will be scanned for variables - strings with a `$` prefix. If one is found the string will be replaced by the value of this variable. The expression string will be executed as JavaScript code*. The result of this execution will then replace the original expression string in the document.

Essentially every feature of JS can be used, including simple arithmetic operations (`+ - * /`), using the `Math` library (e.g. `Math.sqrt()`) or using conditional statements (`ìf (condition) { then-do-this }`). Errors will be caught and shown to the user. The code will be executed as `result = eval(code)`.

Examples:
```
<$ hours $>
<= $hours * 40 =>

<// You can also do (hours will be a separate placeholder though) //>
<< hours >>
<= $hours * 40 =>

<$ name $>
<// We need the quotes here! //>
<= "$name".toUpperCase() =>

<// This will print today's date //>
<= new Date() =>

<// If you want to alert the user do //>
<= if ($hours < 0) { alert("You can not have negative hours!") } =>
```  

*this is a security risk due to danger of XSS and will be replaced by something safer in the future!