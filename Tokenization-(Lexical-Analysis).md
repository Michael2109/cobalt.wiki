In lexical analysis, tokenization is the process of breaking a stream of text up into words, phrases, symbols, or other meaningful elements called tokens. The list of tokens becomes input for further processing such as parsing or text mining.

The tokenizer takes a String and converts it into tokens depending on a set of rules. 

### Example regular expressions and their token enums
```scala
var tokenDatas = new ArrayList[TokenData]
tokenDatas.add(new TokenData(Pattern.compile("^((-)?[0-9]+)"), TokenType.INTEGER_LITERAL))
tokenDatas.add(new TokenData(Pattern.compile("^((-)?[0-9]+[.][0-9])"), TokenType.DOUBLE_LITERAL))
tokenDatas.add(new TokenData(Pattern.compile("^([+][=])"), TokenType.ADD_OPERATOR))
tokenDatas.add(new TokenData(Pattern.compile("^([-][=])"), TokenType.SUBTRACT_OPERATOR))
tokenDatas.add(new TokenData(Pattern.compile("^([*][=])"), TokenType.MULTIPLY_OPERATOR))
tokenDatas.add(new TokenData(Pattern.compile("^([/][=])"), TokenType.DIVIDE_OPERATOR))
tokenDatas.add(new TokenData(Pattern.compile("^(\".*\")"), TokenType.STRING_LITERAL))
tokenDatas.add(new TokenData(Pattern.compile("^([;])"), TokenType.END_STATEMENT))
tokenDatas.add(new TokenData(Pattern.compile("^([:])"), TokenType.COLON))
tokenDatas.add(new TokenData(Pattern.compile("^([==])"), TokenType.EQUAL_TO))
tokenDatas.add(new TokenData(Pattern.compile("^([<])"), TokenType.SMALLER_THAN))
tokenDatas.add(new TokenData(Pattern.compile("^([<=])"), TokenType.SMALLER_THAN_EQUAL))
tokenDatas.add(new TokenData(Pattern.compile("^([>])"), TokenType.LARGER_THAN))
tokenDatas.add(new TokenData(Pattern.compile("^([>=])"), TokenType.LARGER_THAN_EQUAL))
tokenDatas.add(new TokenData(Pattern.compile("^([a-zA-Z][a-zA-Z0-9]*)"), TokenType.IDENTIFIER))
```

### Example using the tokenizer
```
val line:String = "var example:int = 10"
val tokenizer = new Tokenizer(line)
tokenizer.nextToken // skip "var"
val name: String = tokenizer.nextToken.token
tokenizer.nextToken // skip ":"
tokenizer.nextToken // skip "int"
tokenizer.nextToken // skip "="
val value: String = tokenizer.nextToken.token
val block = new IntegerBlock(superBlock, name, value)
```