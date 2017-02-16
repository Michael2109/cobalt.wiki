###Closures
```
val factor = 5
val multiplier = (i:int) = i * factor
```
```
power()<-int: 
  var i:int = 0
  return 
    next: function(): 
      var result:int = Math.pow(i, 2)
      i++
      return result
    
var gen = power();
print(gen.next()) // 0
print(gen.next()) // 1
```