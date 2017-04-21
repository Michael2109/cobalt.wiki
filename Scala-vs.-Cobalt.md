A comparison of syntax/language features.  

# Readability

### Scala
```scala
import java.io._

class Point(val xc: Int, val yc: Int) {
   var x: Int = xc
   var y: Int = yc
   
   def move(dx: Int, dy: Int) {
      x = x + dx
      y = y + dy
      println ("Point x location : " + x)
      println ("Point y location : " + y)
   }
}

class Location(override val xc: Int, override val yc: Int,
   val zc :Int) extends Point(xc, yc){
   var z: Int = zc

   def move(dx: Int, dy: Int, dz: Int) {
      x = x + dx
      y = y + dy
      z = z + dz
      println ("Point x location : " + x)
      println ("Point y location : " + y)
      println ("Point z location : " + z)
   }
}

object Demo {
   def main(args: Array[String]) {
      val loc = new Location(10, 20, 15)

      // Move to a new location
      loc.move(10, 10, 5)
   }
}
```
### Cobalt
```
import java.io.*

class Point(xc: Int, yx: Int)
    mutable x = xc
    mutable y = yc
    
    let move(dx: Int, dy: Int)
        x += dx
        y += dy
        println("Point x location :" + x)
        println("Point y location :" + y)
    
class Location(override xc: Int, override yc: Int, zc :Int) extends Point(xc, yc){
   mutable z: Int = zc

   let move(dx: Int, dy: Int, dz: Int) {
      x += dx
      y += dy
      z += dz
      println ("Point x location : " + x)
      println ("Point y location : " + y)
      println ("Point z location : " + z)

object Demo
   let main (args: Array[String])
      loc = new Location(10, 20, 15)

      // Move to a new location
      loc.move(10, 10, 5)
   

```