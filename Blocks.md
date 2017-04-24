Blocks are used to represent the AST in the memory.  
For every parser there is a block.  

E.g. An IntegerParser creates an IntegerBlock. If the IntegerParser finds an integer definition (regex matches the code) it would create an IntegerBlock object and add it to the tree structure.  

A block uses the arguments input from the parser to generate the ASM code.  
A getOpeningCode(), getBodyCode() and getClosingCode() method is in each Block. This is called when the code is looped through to generate the ASM code.  
