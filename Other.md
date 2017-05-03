### Variable Blocks  
Sometimes a lot of repeated variable calls can be required. 
```
example:Example = new Example()
println(example.id + " " + example.type + " " + example.value + " " + example.name)
```
A shorthand for this could be -
```
example:Example = new Example()
    println(id + " " + type + " " + value + " " + name)
```

### Binary
Allow use of binary values as integers
```
var example:int = 0100100101001b   
```
### Hexadecimal  
Allow the use of hexadecimal values as integers
```
var example:int = 0xab
```
### Arrays - Mutable (To be defined)
```
Undefined
```
### List - Immutable
```
val example:List = List(1,2,3)
```
```
val example:List = List(1,2,3
                    4,5,6)
```
### Maps
Indentation is ignored  if the map extends past multiple lines.
```
val example:Map<String,Integer> = ("One"->1, "two"->2,
                                   "three"->3, "four"->4)
```
### Reflection
Allow finding of types at runtime.
