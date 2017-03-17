### Asynchronous Multithreading
Would start a new thread possible from a thread pool. This could either use default values or have config parameters for how many threads are in the pool etc.
```
// Default
async:
    // do something
    
//Configured - Pass a map
async(configMap):
    // do something
```
If outputting a method return
```
var obj : Example = new Example
var s : String = "Hello ${obj.getWorld}"
```