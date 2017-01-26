
####Block Creation
Blocks are used to represent pieces of code in the memory.  
For every parser there is a block.  
E.g. An IntegerParser creates an IntegerBlock. If the IntegerParser finds an integer definition (regex matches the code) it would create an IntegerBlock object and add it to the tree structure.  
A block uses the arguments input from the parser to generate the ASM code.  
A getOpeningCode(), getBodyCode() and getClosingCode() method is in each Block. This is called when the code is looped through to generate the ASM code.  
```

class IntegerBlock(var superBlock: Block, var name: String, var value: String) extends Block(superBlock, false, true) {
  private var `type`: String = "int"

  def init() {
  }

  def getName: String = {
    return name
  }

  def setName(name: String) {
    this.name = name
  }

  def getValue: String = {
    return value
  }

  def setValue(value: String) {
    this.value = value
  }

  def getType: String = {
    return `type`
  }

  def setType(`type`: String) {
    this.`type` = `type`
  }

  def getOpeningCode: String = {
    return ""
  }

  def getBodyCode: String = {
    return "mv.visitLdcInsn(" + value + ");\n" + "mv.visitVarInsn(ISTORE," + getId + ");\n"
  }

  def getClosingCode: String = {
    return ""
  }

  override def toString: String = {
    return "int: " + name + " = " + value
  }
}
```