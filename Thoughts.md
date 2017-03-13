This page contains any ideas for features that could be included in the language.   

#Properties
##Auto-property initializers  
```
class TimePeriod:
    var seconds:double;
    val Hours:double
        get:
            seconds / 3600
        set:
            seconds = value * 3600
```  
#Automatic Casting
If a float is used when defining an integer it is automatically cast to an integer. 
```
val x:int = 5.0f
```
Equivalent
```
val x:int = (int) 5.0f
```
#Single line to assign multiple values
```cobol
01  input              pic x.
    88 alphabet        value "a" thru "z".
    88 digit           value "0" thru "9".
    88 fullftop        value ".".
```