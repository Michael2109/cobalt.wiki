### Switch - (Will be pattern matching)
In Java a switch statement case can only contain one condition for each case. Instead multiple conditions could be allowed.
```
match value with
    value.method == 1
      // do something
    value.method == 2
      // do something
    _
      print("Default Called") 
```