# Example

```
package asm

import compiler.block.ifs.IfBlock

class MyCode():

    // Constructor Calls
    print("Hello World!")
    int z = 2

    void method():
        int x = 10
        while (x < 20):
            print("Something")
            x += 1
        if (x < 10):
            print("Something else")
        ExampleClass test = new ExampleClass()
        test.add()
        
    void main():
        MyCode myCodeTest = new MyCode()
        myCodeTest.method()
```