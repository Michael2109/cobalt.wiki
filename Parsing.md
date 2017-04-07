Parsing, syntax analysis or syntactic analysis is the process of analysing a string of symbols, either in natural language or in computer languages, conforming to the rules of a formal grammar. 

**How it works?**   
Each line is looped through. A check is made to find what the line represents.  
E.g "x = 5" would be parsed as an declaration of a variable (if not already declared), an assignment and an integer.  
If the line is parsed then it is tokenized. 
After being split into the tokens the tokens are traversed through to get the relevant information to define a new block.

```scala
class IntegerParser extends Parser[IntegerBlock] {
  def shouldParse(line: String): Boolean = {
    return line.matches("int[ ]+[a-zA-Z][a-zA-Z0-9]*[ ]+[=][ ]+[0-9]+")
  }

  def parse(superBlock: Block, tokenizer: Tokenizer): IntegerBlock = {
    tokenizer.nextToken // skip int
    val name: String = tokenizer.nextToken.getToken // get the variable name
    tokenizer.nextToken // skip the "="
    val value: String = tokenizer.nextToken.getToken // get the value assigned
    return new IntegerBlock(superBlock, name, value) // return an IntegerBlock with the arguments entered
  }
}
```
*Update*  
There is now a "getRegexs" method that returns a list of all regular expressions to be looped through when parsing. The "shouldParse" method has been moved to the "Parse" class so it is accessible for all child classes.  
Parsing method had to be changed due to issues caused by reading one line at a time.  
Originally a line would be read, parsed and a block would be generated depending on what the line represented.
```
"val example:int = 10" would have an "IntegerBlock" created to represent it. 
```
What is needed is for a line to be made of multiple blocks. 
```
"val example:int = 10" should be an "IntegerBlock(val example:int)", "AssignmentBlock(=)" and "IntConstantBlock(10)"
```
Another example
```
"while(true) x += 1" would be split into a "WhileBlock" and an "AddBlock".
```
As the file is read line by line it is parsed, split into an array of blocks. Everything will work the same apart from any extra blocks found will be added as a child for the starting block.  
```
"val example:int = 10" should be an "IntegerBlock(val example:int)", "AddOperatorBlock(+), "AssignmentBlock(=)" and "IntegerConstantBlock(10)" 
```
Expressions will have to be added. These will be added to a list within blocks. 
```
x + 5 + 10
```