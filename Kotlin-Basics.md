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

## Return types in kotlin
* Unit
* String
* Int
* Boolean
* Double
* String

Default return type is Unit (same as void in c++)
```
fun main(): Unit {
  println("Testing unit type which is same as void, doesn't return a value)
}
```

## Function Parameters in Kotlin
```
 fun main() {
   GetOneLineIntro("John", 5);
 }

 fun GetOneLineIntro(name: String, age: Int) {
   println("My name is $name and my age is " + age);
 }
```

## Parameters with name
Parameters can have names while calling and order can be anything unlike other c++
```
fun main() {
   GetOneLineIntro(age=5, name="Jone");
 }

 fun GetOneLineIntro(name: String, age: Int) {
   println("My name is $name and my age is " + age);
 }
```

### Parameters can have default value
```
fun main() {
   GetOneLineIntro(age=5);
 }

fun GetOneLineIntro(name: String="Jone", age: Int) {
   println("My name is $name and my age is " + age);
 }
```









