# Tokenization
The tokenizer takes a String and converts it into tokens depending on a set of rules. 
 
```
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