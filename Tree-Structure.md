As the code is parsed a tree structure is generated using blocks.  
A block is a container if it can contain multiple blocks. E.g a class, method, if statement, loop etc.
Each block has a reference to the parent block.
Each block also contains all sub-blocks that are within the block.

```
class ClassName:    // Parent = FileBlock
    
    void method1():    // Parent = ClassBlock
        print("Hello World")    // Parent = MethodBlock
    
    void method2():    // Parent = ClassBlock
        if(true):    // Parent = MethodBlock
            print("true")    // Parent = PrintBlock
```
  
