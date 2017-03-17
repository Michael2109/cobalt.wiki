### If Statements
```
if (condition):
    doSomething
else:
    doSomethingElse
    
// inline
if (condition) doSomething
```
If statement comparisons could be reduced down to much smaller sizes. This would make it less to type and much easier to read.   
*Before*   
```
if(x < 10 && x > 0):
   doSomething
```
*After*
```
if(0 < x < 10):
    doSomething
```