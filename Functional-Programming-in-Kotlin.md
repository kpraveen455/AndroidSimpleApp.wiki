Love this topic — Kotlin’s FP features are *clean* and very practical. Let’s walk through each item **clearly, with intuition + examples**, and I’ll tie them together at the end.

---

# Functional Programming in Kotlin

---

## 1️⃣ Higher-Order Functions

### 👉 What it is

A **higher-order function** is a function that:

* takes another function as a parameter **OR**
* returns a function

### 🧪 Example (takes a function)

```kotlin
fun operate(a: Int, b: Int, op: (Int, Int) -> Int): Int {
    return op(a, b)
}

val result = operate(2, 3) { x, y -> x + y }
```

### 🧪 Example (returns a function)

```kotlin
fun multiplier(factor: Int): (Int) -> Int {
    return { value -> value * factor }
}

val double = multiplier(2)
println(double(5)) // 10
```

🧠 **Most collection operations (`map`, `filter`) are higher-order functions.**

---

## 2️⃣ Lambdas

### 👉 What it is

A **lambda** is an anonymous function.

### Syntax

```kotlin
{ parameters -> body }
```

### 🧪 Examples

```kotlin
val sum = { a: Int, b: Int -> a + b }
println(sum(2, 3))
```

### `it` shortcut (single parameter)

```kotlin
val squares = listOf(1, 2, 3).map { it * it }
```

---

## 3️⃣ Trailing Lambdas

### 👉 What it is

If the **last parameter** of a function is a lambda, you can move it **outside the parentheses**.

### 🧪 Without trailing lambda

```kotlin
operate(2, 3, { a, b -> a + b })
```

### 🧪 With trailing lambda (idiomatic)

```kotlin
operate(2, 3) { a, b -> a + b }
```

### If lambda is the ONLY parameter

```kotlin
run {
    println("Hello Kotlin")
}
```

🧠 This is why Kotlin code reads like DSLs.

---

## 4️⃣ Function Types

### 👉 What it is

Functions have **types**, just like variables.

### Syntax

```kotlin
(A, B) -> C
```

### 🧪 Examples

```kotlin
val sum: (Int, Int) -> Int = { a, b -> a + b }

val printer: (String) -> Unit = { println(it) }
```

### Nullable function types

```kotlin
var callback: (() -> Unit)? = null
callback?.invoke()
```

---

## 5️⃣ Currying

### 👉 What it is

Transforming a function with **multiple arguments** into a **chain of functions**, each taking one argument.

### 🧪 Normal function

```kotlin
fun add(a: Int, b: Int): Int = a + b
```

### 🧪 Curried version

```kotlin
fun add(a: Int): (Int) -> Int {
    return { b -> a + b }
}
```

### Usage

```kotlin
val addFive = add(5)
println(addFive(3)) // 8
```

🧠 Helps with:

* Reusability
* Partial application
* Functional pipelines

---

## 6️⃣ Destructuring (FP perspective)

### 👉 What it is

Breaking an object into **multiple values** directly in function parameters or lambdas.

### 🧪 With data class

```kotlin
data class User(val id: Int, val name: String)

val user = User(1, "Praveen")
val (id, name) = user
```

---

### Destructuring in lambdas (very FP-ish)

```kotlin
val users = listOf(
    User(1, "A"),
    User(2, "B")
)

users.forEach { (id, name) ->
    println(name)
}
```

---

### With maps

```kotlin
val map = mapOf("IN" to "India")

map.forEach { (key, value) ->
    println(value)
}
```

---

## How everything connects 🔗

```kotlin
val result =
    listOf(1, 2, 3, 4)
        .filter { it % 2 == 0 }          // lambda
        .map { it * 10 }                 // higher-order function
        .fold(0) { acc, v -> acc + v }   // trailing lambda
```

---

## Common mistakes 🚨

❌ Overusing lambdas (hurts readability)
❌ Deeply nested lambdas
❌ Ignoring function types
❌ Destructuring too many fields

---

## Interview one-liners 🎯

* Higher-order functions take or return functions
* Lambdas are anonymous functions
* Trailing lambdas improve readability
* Function types describe function signatures
* Currying enables partial application
* Destructuring uses `componentN()` internally

---

If you want next:

* Inline vs noinline vs crossinline
* Performance of lambdas
* Kotlin DSL examples
* FP interview problems with solutions

Just say 👍
