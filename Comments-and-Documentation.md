### Single line comment
```
# This is a single line comment
```
### Multiline comment
```
/*
  This is a multi line comment   
*/
```
### Cobalt documentation comment
```
/**
 * Class Description
 * @param nameInit The persons name
 */
class Person(nameInit: String)
    
/** The age of the person **/
public
  val name:String = nameInit
    
/**
* Creates a greeting method for a perso
*
* @param otherPerson The person to greet
* @return the greeting message
*/
greet :: String -> String
greet otherPerson = 
  "Hello $otherPerson"
```