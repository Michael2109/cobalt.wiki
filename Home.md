Welcome to the Cobalt project.

#What is Cobalt?  
Cobalt is an object oriented and functional language that runs on the JVM.

The target is to create a language that is highly scalable, readable and thread safe. Also to combine object oriented and functional aspects to make the language very powerful with few lines. 

Currently the project is at the initial stages but is built on a very strong structure that should allow for the flexibility to move in any direction we please. I'm very open to new ideas for the project so if you feel anything should be added/considered then add it as an issue!   

We're currently looking for contributors so if you are interested then please get in contact!

##Scala main similarities and differences?  
###Similarities
* Like Scala it would be frowned upon to use "var" and "null" values as this promotes well written code. Immutability would lower the overall amount of errors in a program as it develops to a larger scale.   

###Differences
* One issue I've found with Scala is that it there are a variety of ways that the same code can be written. In production this can lead to many different code styles being used that can lower productivity if not controlled correctly. Cobalt will be a language that is focused on having a very strong structure. This will be done by having the syntax written in such ways to allow for high readability and following of particular rules.  
* Classes would be automatically sealed unless the user explicitly changes this. This means that only when the user allows for methods to be inherited when needed.  
* An open type system would allow for other file formats such as XML and JSON to be treated as though they are objects. This would mean that elements within the files would be easily accessible.  
* Automatic synchronization to allow for the user to not worry about concurrency errors.  


##Brief Overview
The compiler is made of four main sections. This structure should allow for expansion in any direction.  

###Parsing
Parsing is first done using regular expressions to decide what a string represents.  
E.g. Regular expression for defining an primitive integer. 
```
"var[ ]+[a-zA-Z][a-zA-Z0-9]*[ ]*:int[ ]*[=][ ]*[0-9]+[ ]*"
```

###Tokenization  
When parsing has decided what the string represents it then tokenizes it. This is splitting a string into tokens. The tokens can then be iterated through to get the value and the type.
```
val tokenizer = new Tokenizer(line)
tokenizer.nextToken // skip "var"
val name: String = tokenizer.nextToken.token
tokenizer.nextToken // skip ":"
tokenizer.nextToken // skip "int"
tokenizer.nextToken // skip "="
val value: String = tokenizer.nextToken.token
val block = new IntegerBlock(superBlock, name, value)
```

###Blocks  
When the string is tokenized a new block is created with the relevant information used as arguments. The generated block stores all information required to generate byte code. 
```
package compiler.block.primitives

import compiler.block.Block

class IntegerBlock(var superBlockInit: Block, var name: String, var value: String) extends Block(superBlockInit, false, true) {

  def init() {}

  def getName: String = name

  def getValue: String = value

  def getType: String = "int"

  def getOpeningCode: String = {
    asm.visitLdcInsn("new Integer(" + value + ")") +
      asm.visitVarInsn("ISTORE", id)
  }

  def getClosingCode: String = {
    ""
  }

  override def toString: String = "int: " + name + " = " + value

}
```
###Bytecode generation
As the code is looped through line by line a block structure is created. A block contains a reference to its parent and a list of sub blocks depending on whether it contains nested blocks within it. E.g. A while loop block would have anything defined inside it as a sub block.   
Blocks are recursively looped through and have the getOpeningCode and getClosingCode methods called to generate the bytecode. The resulting string is written to a file. 
```
def getOpeningCode: String = {
  asm.visitLdcInsn("new Integer(" + value + ")") +
    asm.visitVarInsn("ISTORE", id)
}

def getClosingCode: String = {
  ""
}
```
**UPDATE**  
Blocks will continue to have the "getOpeningCode()" and "getClosingCode()" methods. Instead of defining each line of the returned string in these methods the block will contain a "Generator" instance. This class will contain methods to generate the ASM code to abstract out the code.  
```
// Generator Instance - (Defined in the AbstractBlock class)
val generator:AbstractGenerator = new IntegerGen()

def getOpeningCode: String = {
  generator.getCode()
}

def getClosingCode: String = {
  ""
}
```