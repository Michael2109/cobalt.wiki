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
