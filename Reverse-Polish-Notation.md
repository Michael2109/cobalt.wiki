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
