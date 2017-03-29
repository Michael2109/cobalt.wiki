### Class Definitions
The constructor is anything within the class but outside of other methods. Otherwise constructors can be overloaded.   
Constructors can have default values.
```
class MyClass:
    
    a, b:int
    
    // Constructor
    MyClass() : this(42)
        print("Constructor")
    
    // Overloading a constructor
    MyClass(a:int = 5, b:int = 10):
        this.a = a  //a = 42
        this.b = b  // b = 10
```
Class Regex
```
(public[ ]+|protected[ ]+|internal[ ]+)?(open[ ]+|abstract[ ]+)*class[ ]+[a-zA-Z][a-zA-Z0-9]*[ ]*\((([ ]*[a-zA-Z][a-zA-Z0-9]*[ ]*:[ ]*[a-zA-Z][a-zA-Z0-9]*[ ]*[,]?)*)*\)([ ]+extends[ ]+[a-zA-Z][a-zA-Z0-9]*)?+([ ]+implements[ ]+[a-zA-Z][a-zA-Z0-9]*([,][a-zA-Z][a-zA-Z0-9]*)*)?
```

### Method definition
Methods can have default values.
```
def methodName(x : int = 5) <- void:
    // doSomething
```
Methods automatically return "this" if no type is entered. This would be useful for builders as a reference to the class is always returned. 
```
def methodName(x : int = 5):
    // doSomething
    // returns this
```
### Create an instance of an object
```
val example:MyClass = new MyClass()
```
### Method calls
Methods with no parameters don't require parenthesis
```
obj.methodName       // No Parameters
obj.methodName(5)    // int parameter
```