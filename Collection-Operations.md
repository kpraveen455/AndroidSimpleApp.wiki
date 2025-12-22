<html><head></head><body><p>Awesome — this is the <strong>core of Kotlin’s functional style</strong>. Once this clicks, reading Kotlin code feels effortless 😌<br>Let’s go operation by operation, with <strong>what it does, when to use it, and examples</strong>.</p><hr><h1>Collection Operations in Kotlin</h1><p>Assume:</p><pre><code class="language-kotlin">val numbers = listOf(1, 2, 3, 4, 5)
</code></pre><hr><h2>1️⃣ <code inline="">filter</code></h2><h3>👉 Select elements that match a condition</h3><pre><code class="language-kotlin">val evens = numbers.filter { it % 2 == 0 }
// [2, 4]
</code></pre><p>🧠 Keeps elements where condition = <code inline="">true</code></p><hr><h2>2️⃣ <code inline="">map</code></h2><h3>👉 Transform each element</h3><pre><code class="language-kotlin">val squares = numbers.map { it * it }
// [1, 4, 9, 16, 25]
</code></pre><p>🧠 Output size = input size (always)</p><hr><h2>3️⃣ <code inline="">forEach</code></h2><h3>👉 Perform an action (no result)</h3><pre><code class="language-kotlin">numbers.forEach {
    println(it)
}
</code></pre><p>🧠 Use for side effects (logging, UI updates)</p><p>❌ Don’t use to build collections</p><hr><h2>4️⃣ <code inline="">reduce</code></h2><h3>👉 Combine elements into <strong>one value</strong></h3><p>(no initial value)</p><pre><code class="language-kotlin">val sum = numbers.reduce { acc, value -&gt;
    acc + value
}
// 15
</code></pre><p>🚨 Throws exception if list is empty</p><hr><h2>5️⃣ <code inline="">fold</code></h2><h3>👉 Like <code inline="">reduce</code>, but with <strong>initial value</strong></h3><pre><code class="language-kotlin">val sum = numbers.fold(10) { acc, value -&gt;
    acc + value
}
// 25
</code></pre><p>✔ Safe for empty collections<br>✔ More flexible</p><hr><h2>6️⃣ <code inline="">groupBy</code></h2><h3>👉 Group elements by a key</h3><pre><code class="language-kotlin">val grouped = numbers.groupBy { it % 2 }
// {1=[1,3,5], 0=[2,4]}
</code></pre><p>🧠 Result type:</p><pre><code class="language-kotlin">Map&lt;K, List&lt;T&gt;&gt;
</code></pre><hr><h2>7️⃣ <code inline="">sortedBy</code></h2><h3>👉 Sort by a selector</h3><pre><code class="language-kotlin">val sorted = numbers.sortedBy { it }
// Ascending
</code></pre><p>Descending:</p><pre><code class="language-kotlin">numbers.sortedByDescending { it }
</code></pre><p>🧠 Returns a <strong>new list</strong></p><hr><h2>8️⃣ <code inline="">find</code></h2><h3>👉 Find first matching element</h3><pre><code class="language-kotlin">val firstEven = numbers.find { it % 2 == 0 }
// 2
</code></pre><p>✔ Returns nullable<br>✔ Same as <code inline="">firstOrNull</code></p><hr><h2>9️⃣ <code inline="">any</code>, <code inline="">all</code>, <code inline="">none</code></h2><h3>👉 Boolean checks</h3><pre><code class="language-kotlin">numbers.any { it &gt; 4 }     // true
numbers.all { it &gt; 0 }     // true
numbers.none { it &lt; 0 }    // true
</code></pre><p>🧠 Very readable conditions</p><hr><h2>🔟 Destructuring Declarations</h2><h3>👉 Unpack values into variables</h3><h3>With data class</h3><pre><code class="language-kotlin">data class User(val id: Int, val name: String)

val user = User(1, "Praveen")
val (id, name) = user
</code></pre><hr><h3>In loops</h3><pre><code class="language-kotlin">val map = mapOf("US" to "USA", "IN" to "India")

for ((key, value) in map) {
    println("$key -&gt; $value")
}
</code></pre><hr><h3>With <code inline="">entries</code></h3><pre><code class="language-kotlin">map.entries.forEach { (key, value) -&gt;
    println(key)
}
</code></pre><hr><h2>Real-world chaining example 🔥</h2><pre><code class="language-kotlin">val result = numbers
    .filter { it % 2 == 0 }
    .map { it * 10 }
    .sortedByDescending { it }
    .find { it &gt; 20 }
</code></pre><p>🧠 Read top → bottom like a sentence</p><hr><h2>reduce vs fold (important interview Q)</h2>
Feature | reduce | fold
-- | -- | --
Initial value | ❌ No | ✅ Yes
Empty list safe | ❌ No | ✅ Yes
Flexibility | Less | More

You’re right — thanks for calling that out 👍
Let’s **properly and completely cover Destructuring Declarations**, not just a quick mention.

---

# Destructuring Declarations in Kotlin

## 👉 What is Destructuring?

Destructuring lets you **unpack an object into multiple variables** in one line.

It works via **`componentN()` functions** under the hood.

---

## 1️⃣ Destructuring with `data class` (most common)

### 🧪 Example

```kotlin
data class User(val id: Int, val name: String, val age: Int)

val user = User(1, "Praveen", 30)

val (id, name, age) = user
```

Equivalent to:

```kotlin
val id = user.component1()
val name = user.component2()
val age = user.component3()
```

---

## 2️⃣ Ignoring values with `_`

If you don’t need all values:

```kotlin
val (_, name, _) = user
println(name)
```

Clean and expressive.

---

## 3️⃣ Destructuring in `for` loops

### With `Map`

```kotlin
val countries = mapOf(
    "IN" to "India",
    "US" to "USA"
)

for ((code, country) in countries) {
    println("$code -> $country")
}
```

Without destructuring (ugly 😅):

```kotlin
for (entry in countries) {
    println(entry.key)
}
```

---

## 4️⃣ Destructuring in lambdas

### 🧪 Example

```kotlin
countries.forEach { (code, country) ->
    println(country)
}
```

---

## 5️⃣ Destructuring with `Pair` and `Triple`

```kotlin
val pair = Pair(1, "One")
val (number, text) = pair
```

```kotlin
val triple = Triple(1, "One", true)
val (n, t, flag) = triple
```

---

## 6️⃣ Destructuring function return values

### 🧪 Example

```kotlin
fun getUser(): User {
    return User(1, "Praveen", 30)
}

val (id, name, age) = getUser()
```

Very common in clean APIs.

---

## 7️⃣ Destructuring Lists (limited but useful)

```kotlin
val list = listOf(10, 20, 30)

val (a, b, c) = list
```

⚠️ If list has fewer elements → `IndexOutOfBoundsException`

---

## 8️⃣ Custom destructuring (`componentN()`)

You can enable destructuring for your own class:

```kotlin
class Point(val x: Int, val y: Int) {
    operator fun component1() = x
    operator fun component2() = y
}

val point = Point(10, 20)
val (x, y) = point
```

---

## 9️⃣ Destructuring + Collection Operations (real-world)

```kotlin
val users = listOf(
    User(1, "A", 25),
    User(2, "B", 30)
)

users
    .map { (_, name, age) -> "$name is $age years old" }
    .forEach { println(it) }
```

---

## Common mistakes 🚨

❌ Destructuring non-stable objects
❌ Destructuring mutable lists blindly
❌ Over-destructuring (hurts readability)

---

## When to use destructuring (best practice)

✅ Data classes
✅ Maps & entries
✅ Function results
❌ Large objects with many fields

---

## Interview-ready one-liners 🎯

* Destructuring works via `componentN()` functions
* `data class` provides them automatically
* `_` ignores unused values
* Commonly used with maps and lambdas

---

If you want next:

* Tricky interview questions on destructuring
* How destructuring impacts performance
* Clean Android examples (ViewModel / UI state)

Just say 👍
