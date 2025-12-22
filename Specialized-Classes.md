<html><head></head><body><p>Got it — here’s a <strong>clear, practical breakdown of Kotlin Specialized Classes</strong>, with <em>what they’re for</em>, <em>when to use them</em>, and <em>simple examples</em>. Think of this as your mental cheat sheet 👇</p><hr><h2>1️⃣ <code inline="">data class</code></h2><h3>👉 Purpose</h3><p>To <strong>hold data</strong>. Kotlin auto-generates a bunch of boilerplate for you.</p><h3>✅ What Kotlin gives you for free</h3><ul><li><p><code inline="">toString()</code></p></li><li><p><code inline="">equals()</code> / <code inline="">hashCode()</code></p></li><li><p><code inline="">copy()</code></p></li><li><p><code inline="">componentN()</code> (for destructuring)</p></li></ul><h3>📌 Rules</h3><ul><li><p>Primary constructor must have at least <strong>one <code inline="">val</code> or <code inline="">var</code></strong></p></li><li><p>Properties in primary constructor define equality</p></li></ul><h3>🧪 Example</h3><pre><code class="language-kotlin">data class User(val id: Int, val name: String)

val u1 = User(1, "Praveen")
val u2 = u1.copy(name = "Raj")
</code></pre><h3>🧠 When to use</h3><ul><li><p>API responses</p></li><li><p>UI state models</p></li><li><p>Database entities</p></li></ul><hr><h2>2️⃣ <code inline="">enum class</code></h2><h3>👉 Purpose</h3><p>To represent a <strong>fixed set of constants</strong></p><h3>📌 Characteristics</h3><ul><li><p>Each enum is a <strong>singleton</strong></p></li><li><p>Can have properties and functions</p></li><li><p>Often used with <code inline="">when</code></p></li></ul><h3>🧪 Example</h3><pre><code class="language-kotlin">enum class OrderStatus(val isFinal: Boolean) {
    PENDING(false),
    SHIPPED(false),
    DELIVERED(true),
    CANCELLED(true)
}
</code></pre><h3>🧠 Usage</h3><pre><code class="language-kotlin">when (status) {
    OrderStatus.PENDING -&gt; ...
    OrderStatus.DELIVERED -&gt; ...
}
</code></pre><h3>🧠 When to use</h3><ul><li><p>States</p></li><li><p>Modes</p></li><li><p>Fixed options (Days, Status, Roles)</p></li></ul><hr><h2>3️⃣ <code inline="">sealed class</code></h2><h3>👉 Purpose</h3><p>To represent a <strong>restricted class hierarchy</strong><br>All subclasses are <strong>known at compile time</strong></p><h3>📌 Key points</h3><ul><li><p>Subclasses must be in the <strong>same file</strong></p></li><li><p>Perfect for <strong>state modeling</strong></p></li><li><p><code inline="">when</code> becomes <strong>exhaustive</strong> (no <code inline="">else</code> needed)</p></li></ul><h3>🧪 Example</h3><pre><code class="language-kotlin">sealed class Result {
    data class Success(val data: String) : Result()
    data class Error(val message: String) : Result()
    object Loading : Result()
}
</code></pre><h3>🧠 Usage</h3><pre><code class="language-kotlin">when (result) {
    is Result.Success -&gt; println(result.data)
    is Result.Error -&gt; println(result.message)
    Result.Loading -&gt; println("Loading...")
}
</code></pre><h3>🧠 When to use</h3><ul><li><p>UI states</p></li><li><p>API results</p></li><li><p>Navigation events</p></li></ul><hr><h2>4️⃣ <code inline="">sealed interface</code></h2><h3>👉 Purpose</h3><p>Same idea as sealed class, but <strong>more flexible</strong><br>Allows <strong>multiple inheritance</strong></p><h3>🧪 Example</h3><pre><code class="language-kotlin">sealed interface UiEvent

data class Click(val id: Int) : UiEvent
data object ScreenLoad : UiEvent
</code></pre><h3>🧠 When to use</h3><ul><li><p>Events</p></li><li><p>Actions</p></li><li><p>When you want classes to extend something else too</p></li></ul><hr><h2>5️⃣ <code inline="">object</code> (Singleton)</h2><h3>👉 Purpose</h3><p>To create <strong>exactly one instance</strong></p><h3>📌 Characteristics</h3><ul><li><p>Thread-safe</p></li><li><p>Initialized lazily</p></li><li><p>No constructor</p></li></ul><h3>🧪 Example</h3><pre><code class="language-kotlin">object SessionManager {
    var token: String? = null
}
</code></pre><h3>🧠 When to use</h3><ul><li><p>Managers</p></li><li><p>Utilities</p></li><li><p>In-memory cache</p></li></ul><hr><h2>6️⃣ <code inline="">companion object</code></h2><h3>👉 Purpose</h3><p>To define <strong>static-like members</strong> inside a class</p><h3>📌 Key idea</h3><ul><li><p>Belongs to the <strong>class</strong>, not instance</p></li><li><p>Can implement interfaces</p></li><li><p>Can be named</p></li></ul><h3>🧪 Example</h3><pre><code class="language-kotlin">class User private constructor(val name: String) {

    companion object Factory {
        fun create(name: String): User {
            return User(name)
        }
    }
}
</code></pre><h3>🧠 Usage</h3><pre><code class="language-kotlin">val user = User.create("Praveen")
</code></pre><h3>🧠 When to use</h3><ul><li><p>Factory methods</p></li><li><p>Constants</p></li><li><p>Static helpers</p></li></ul><hr><h2>🔥 Quick Comparison Table</h2>
Feature | Use Case
-- | --
data class | Hold data
enum class | Fixed constants
sealed class | Restricted states
sealed interface | Flexible state/event modeling
object | Singleton
companion object | Static members



***



In Kotlin, a **Companion Object** is a special object tied to a class rather than an instance. It allows you to call members (methods or properties) using just the class name, similar to `static` members in Java.

While usually anonymous, you can actually give a companion object a **specific name**.

### 1. The Syntax

By default, a companion object is named `Companion`. However, you can provide a custom name immediately after the `companion object` keywords.

```kotlin
class DatabaseConnection {
    // We name the companion object "Factory"
    companion object Factory {
        fun create(): DatabaseConnection = DatabaseConnection()
    }
}

```

### 2. How to Call It

You have two ways to access the members:

1. **Class Name (Standard):** You can ignore the name entirely.
```kotlin
val conn = DatabaseConnection.create() 

```


2. **Explicit Name:** You can include the name in the call.
```kotlin
val conn = DatabaseConnection.Factory.create()

```



### 3. Why give it a name?

#### A. Improved Readability (Semantic Meaning)

Giving the object a name like `Factory`, `Defaults`, or `Config` provides context to what the static-like members are actually doing.

#### B. Java Interoperability (The Most Common Reason)

In Kotlin, you just call `ClassName.method()`. But in **Java**, Kotlin's companion objects are compiled into inner classes.

* **Without a name:** Java must call `DatabaseConnection.Companion.create();`
* **With a name:** Java calls `DatabaseConnection.Factory.create();`

This makes the code look much more natural and professional when your Kotlin code is being used by Java developers.

#### C. Implementing Interfaces

Sometimes a companion object needs to implement an interface. Naming it helps clarify its role as an implementation of that interface.

```kotlin
interface Validator<T> {
    fun isValid(value: T): Boolean
}

class User(val email: String) {
    // Named companion implementing an interface
    companion object EmailValidator : Validator<User> {
        override fun isValid(value: User): Boolean = value.email.contains("@")
    }
}

```

### Summary

* **Default Name:** If you don't provide one, it is called `Companion`.
* **Custom Name:** You can name it (e.g., `Factory`) to make it clearer or to provide better naming for Java consumers.
* **Access:** It doesn't change how you call it in Kotlin (`Class.member`), but it changes the path in Java (`Class.Name.member`).