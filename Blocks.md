Blocks are used to represent pieces of code in the memory.  
For every parser there is a block.  

E.g. An IntegerParser creates an IntegerBlock. If the IntegerParser finds an integer definition (regex matches the code) it would create an IntegerBlock object and add it to the tree structure.  

A block uses the arguments input from the parser to generate the ASM code.  
A getOpeningCode(), getBodyCode() and getClosingCode() method is in each Block. This is called when the code is looped through to generate the ASM code.  
```scala
class IntegerBlock(var superBlockInit: Block, var name: String, var value: String) extends Block(superBlockInit, false, true) {

  def init() {}

  def getName: String = name

  def getValue: String = value

  def getType: String = "int"

  def getOpeningCode: String = {
    return ASMGenerator.getInstance.visitLdcInsn(value) +
      ASMGenerator.getInstance.visitVarInsn(id)
  }

  def getClosingCode: String = {
    return ""
  }

  override def toString: String = "int: " + name + " = " + value

}
```