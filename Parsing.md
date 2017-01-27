Parsing, syntax analysis or syntactic analysis is the process of analysing a string of symbols, either in natural language or in computer languages, conforming to the rules of a formal grammar. 

**How it works?**   
Each line is looped through. A check is made to find what the line represents.  
E.g "int x = 5" would be parsed as an integer definition. 
If the line is parsed then it is tokenized. 
After being split into the tokens the tokens are traversed through to get the relevant information and a new block is created. 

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