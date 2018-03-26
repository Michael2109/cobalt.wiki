# Class Definitions   
Constructors can have default values.  
Mutable as mutability will be being supported.  
```
class MyClass
    
private 
  var a, b:Int
    
# Constructor
this() : this(42)
  print("Constructor")
    
# Overloading a constructor and including default values
this(a:Int = 5, b:Int = 10)
  this.a = a  # a = 42
  this.b = b  # b = 10

# Function definition
Functions can have default values.  
```
functionName : Int -> ReturnType
functionName (x = 5) = 
    // doSomething
```
Functions automatically return "this" if no type is entered. This would be useful for builders as a reference to the class is always returned. 
```
functionName =
    // doSomething
    // returns this
```
# Create an instance of an object
```
val example: MyClass = new MyClass(arg1, arg2)
```
# Method calls
Methods with no parameters don't require parenthesis
```
obj.methodName       // No Parameters
obj.methodName(5)    // int parameter
```