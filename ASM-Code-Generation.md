####ASM Code Generation
The tree structure is looped through calling the getOpeningCode(), getBodyCode() and getClosingCode() methods to recursively generate the file.  
```
 def generateASM(block: Block) {
    if (block.isInstanceOf[MethodBlock]) {
      val b: MethodBlock = block.asInstanceOf[MethodBlock]
      p(b.getOpeningCode)
      p(b.getBodyCode)
    }
    else {
      if (block.getOpeningCode != null && block.getOpeningCode != "") p(block.getOpeningCode)
      if (block.getBodyCode != null && block.getBodyCode != "") p(block.getBodyCode)
    }
    for (sub <- block.getSubBlocks) {
      generateASM(sub)
    }
    if (block.getClosingCode != null && block.getClosingCode != "") p(block.getClosingCode)
  }
```