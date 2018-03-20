### For Loop (Including index)
```
for(element <- elements index i):
   doSomething(i)
   
// inline
for(element <- elements index i) doSomething(i)
```
### For Loop (Map example)
```
for(element <- map):
    print(element.key + " " + element.value)
```
### Nested For Loop
```
for(l1Element <- list1 : l2Element <- list2):
    doSomething
```
### Nested For Loop (Including index)
```
for(l1Element <- list1 index x: l2Element <- list2 index y):
    doSomething(x,y)
```