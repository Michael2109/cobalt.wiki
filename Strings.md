### Double quoted String  
```
"This is a double quoted String"  
```
### Triple single quoted String (To be discussed)
Instead of having to separate a String out like so
```
"Multiple lines" +
"Are split up" +
"into sections"
```
This could be used instead
```
'''
Multiple lines
are treated 
as one
'''
```
### String interpolation   
To make the code more readable and require less typing variables could be included inside the string and the compiler do all of the work.    
```
var x : int = 5
var y : int = 10
var s : String = "x = $x and y = $y"
```
If outputting a variable within a class
```
var y : Example = new Example
var s : String = "y = ${y.someVar}"
```
### Slashy Strings
Useful for regular expressions instead of having to escape single or double quotes   
```
var example:String = /Example String/
```
### Special Characters
To ascape special characters use "\"   
```
"\"Something\""
```
| Escape Sequence | Character        |
| --------------- |:----------------:|
| \t              | Tabulation       |
| \b              | Backspace        |
| \n              | Newline          |
| \r              | Carriage Return  |
| \f              | Formfeed         |
| \\              | Backslash        |
| \'              | Single Quote     |
| \"              | Double Quote     |
