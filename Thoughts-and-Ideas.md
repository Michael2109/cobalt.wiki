This page contains any ideas for features that could be included in the language.   

# JS Feature
```
function fn(){
    var cat = "meow";
    var dog = "woof";
    return [cat,dog];
};

var [cat,dog] = fn();  // Handy!

alert(cat);
alert(dog);
```

# Ternary
```
if (a == 0)
    a = 1;
else
    b = 1;
```
Cobalt
```
(a == 0 ? a : b) = 1;
```


# Automatically return "this"
This would shorten code as in some situations a new object has to be defined to do this.  
Scala
```scala
val file = new File("example.txt")
file.mkdirs
file.creatFile
```
Cobalt
```
new File("example.txt").mkdirs.createFile
```

# Using Keyword
Automatically dispose any open connections etc to tidy code and lower risks.  

# Improve immutability
In some cases you don't know how many times a recursive method should be called. This means you are left with code that requires a while loop that performs a check each loop and also means immutability isn't possible.   
Here's an example with a line tokenizer.  
```scala
val tokenizer = new Tokenizer("This is an example")
val statementTokens = new ListBuffer[Token] // Extract information from within the parenthesis

while(tokenizer.peek != null){
    statementTokens += tokenizer.nextToken
}
```
Cobalt example (Need to decide best method of solving this)
```
tokenizer = new Tokenizer("This is an example")
statementTokens = while(tokenizer.peek != null) _ + tokenizer.nextToken
```

# Properties
## Auto-property initializers  
```
class TimePeriod:
    var seconds:double;
    val Hours:double
        get:
            seconds / 3600
        set:
            seconds = value * 3600
```  
## Multiple arguments
Multiple arguments can be listed using the variable name. This could replace builders in some cases as it is much more readable and requires a lot less code.  
```
new ExampleClass(
    :exampleVar1 = "Example1"
    :exampleVar2 = "Example2"
)
```
# Automatic Casting
If a float is used when defining an integer it is automatically cast to an integer. 
```
x:int = 5.0f
```
Equivalent
```
x:int = (int) 5.0f
```
# Single line to assign multiple values
```cobol
01  input              pic x.
    88 alphabet        value "a" thru "z".
    88 digit           value "0" thru "9".
    88 fullftop        value ".".
```
# Let, fun and function (F#)
let binds a value with a symbol. The value can be a plain type like an int or a string, but it can also be a function. In FP functions are values and can be treated in the same way as those types.

fun is a keyword that introduces an anonymous function - think lambda expression if you're familiar with C#.

Those are the two important ones, in the sense that all the others usages you've seen can be thought as syntax sugar for those two. So to define a function, you can say something like this:
``` f#
 let myFunction = 
     fun firstArg secondArg ->
        someOperation firstArg secondArg
```
And that's very clear way of saying it. You declare that you have a function and then bind it to the myFunction symbol.

But you can save yourself some typing by just conflating anonymous function declaration and binding it to a symbol with let:
``` f#
 let myFunction firstArg secondArg =
    someOperation firstArg secondArg  
```
What function does is a bit trickier - you combine an anonymous single-argument function declaration with a match expression, by matching on an implicit argument. So these two are equivalent:
``` f#
let myFunction firstArg secondArg =
    match secondArg with
    | "foo" -> firstArg
    | x -> x

let myFunction firstArg = function
    | "foo" -> firstArg
    | x -> x    
```
If you're just starting on F#, I'd steer clear of that one. It has its uses (mainly for providing succinct higher order functions for maps/filters etc.), but results in code less readable at a glance.

# If
If-else statement combining into shorter neater code.
```
//Original
if(true):
    println("This is always printed")
else: 
    println("This is never printed")

```
```
ifElse(true):
    println("This is always printed)
    println("This is never printed")
```

# If-Let
```
user=> (defn positive-number-seq [numbers]
         (if-let [pos-nums (seq (filter pos? numbers))]
          pos-nums
          "no positive numbers"))
```
# User can add bytecode within classes
Allow for users to add their own bytecode to add their own features dynamically to the language

# Lists
contains, filter, map, exists, sort, etc to be added. 

# ?? to check if null
```
val result:String = value1 ?? value2 ?? value3 ?? ""
```
# Aliased Generics 
```
using ASimpleName = Dictionary<string, Dictionary<string, List<string>>>;
```
It allows you to use ASimpleName, instead of Dictionary<string, Dictionary<string, List<string>>>.
```
var _foo;

public IList<Foo> ListOfFoo 
    { get { return _foo ?? (_foo = new List<Foo>()); } }
```