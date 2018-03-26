```
private              // Can only be accessed within the class
protected            // Can be accessed by a child class
public               // Can be accessed outside the package
```

The language will focus on keeping a good structure throughout a project. To do so public, protected and private define entire blocks in comparison to individual methods/variables.  
```
package asm

import compiler.block.ifs.IfBlock

class MyCode(xx:int, yy:int):

public:
  method1

  static: 
    main

private:
  privateMethod


method1 : Int -> void
method1 x = 
  while (x < 10)
    print("Hello World!!!")
    x += 1

main : Array[String] -> void
main args:
  val z: int = 10
  val longTest: long
  val ty: int = 15
  val shortTest: short
  val stringTest: String = "stringTest"
  val myCode: MyCode = new MyCode(z, ty)
  val y: int = 1
  val w: float = 2.0f
  myCode.method1(y)



privateMethod : Int -> void
privateMethod y
  val yy: int = 10


noModifierMethod : Int -> void
noModifierMethod z =
  val test: int = 35
```