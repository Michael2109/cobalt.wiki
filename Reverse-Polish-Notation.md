Reverse Polish notation (RPN) is a mathematical notation in which every operator follows all of its operands, in contrast to Polish notation (PN), which puts the operator before its operands. It is also known as postfix notation.   

### Using Reverse Polish Notation  
```
val x:int = 10 + 15 - b   
```
"10", "15" and "b" would each be contained within a VariableBlock.   
"-" would be contained within an OperatorBlock  
"=" will be an "AssignmentBlock"  

Need to convert "10 + 15 + b" to reverse polish notation.  
Should be "10 15 + 7 -"
Should have a Utils method that takes a list of blocks and will return them in reverse polish order. These then get printed and stored in the variable id that the assignment is being performed to. 

If an "=" is used then the relevant "$STORE" will be used at the end for the variable ID.

#### Example algorithm implemented in Java  
This algorithm has been incoorporated using Blocks instead of Strings. Reordering of the Blocks works using parenthesis.  
http://andreinc.net/2010/10/05/converting-infix-to-rpn-shunting-yard-algorithm/

#### Testing
```
assertequals("1", "1"); // positive number
assertequals("-1", "-1"); // negative number
assertequals("1+1", "1 1 +"); // simple addition
assertequals(" 1 + 1 ", "1 1 +"); // simple addition with whitechars
assertequals(" 1 + +1 ", "1 -1 +"); // simple addition with pos. number & whitechars
assertequals(" 1 + -1 ", "1 -1 +"); // simple addition with neg. number & whitechars
assertequals("(1+1)", "1 1 +"); // simple addition with brackets

assertequals("52+(1+2)*4-3", "52 1 2 + 4 * 3 -");
assertequals("52+((1+2)*4)-3", "52 1 2 + 4 * 3 -");
assertequals("(52+1+2)*4-3", "52 1 + 2 + 4 * 3 -");
```

#### Complete
Reverse polish notation has now been incorporated into the project and will reorder a list of Blocks.