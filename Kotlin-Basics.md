# Kotlin

## Basic Hello world function
```
fun main() {
    println("Hello, Android")
}
```

Kotlin Playground Link to try above code
https://developer.android.com/training/kotlinplayground

## Variables in Kotlin
### * val
Example
```
 fun main() {
  val x = 10
  println("Value of x: " + x)
 }
```

Note : val cant be modified so below program will give error
```
 fun main() {
  val x = 10
  x = 20
  println("Value of x: " + x)
 }
```
### * var

var can be reassigned
```
 fun main() {
  var x = 10
  x = 20
  println("Value of x: " + x)
 }
```

## Data Types in Kotlin
* String
* Int
* Float
* Double
* Boolean

Variables with type
```
 fun main() {
  var x : String = "abc"
  println("Value of x: " + x);
 }
```

Variable with implicit type
```
 fun main() {
  var x = "abc"
  println("Value of x: " + x);
 }
```






