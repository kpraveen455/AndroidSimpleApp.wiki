<html><head></head><body><p>Perfect — exception handling in Kotlin is familiar if you know Java, but Kotlin has a few <strong>Kotlin-specific nuances</strong>. Let’s go <strong>from basics → advanced → best practices</strong>.</p><hr><h1>Exception Handling in Kotlin</h1><hr><h2>1️⃣ <code inline="">try / catch / finally</code></h2><h3>Basic syntax</h3><pre><code class="language-kotlin">try {
    val result = 10 / 0
} catch (e: ArithmeticException) {
    println("Caught exception: ${e.message}")
} finally {
    println("Always executed")
}
</code></pre><ul><li><p><code inline="">try</code> → risky code</p></li><li><p><code inline="">catch</code> → handles specific exceptions</p></li><li><p><code inline="">finally</code> → always executes, for cleanup</p></li></ul><hr><h3>Multiple catches</h3><pre><code class="language-kotlin">try {
    riskyOperation()
} catch (e: IOException) {
    println("IO Error")
} catch (e: Exception) {
    println("General Error")
}
</code></pre><p>✅ Most specific exception <strong>first</strong>, general <strong>last</strong></p><hr><h3>Kotlin-specific nuance</h3><ul><li><p>No <strong>checked exceptions</strong> like Java → you don’t have to declare <code inline="">throws</code></p></li><li><p>All exceptions are <strong>unchecked</strong></p></li></ul><hr><h2>2️⃣ <code inline="">throw</code></h2><h3>Purpose</h3><p>Explicitly throw an exception</p><pre><code class="language-kotlin">fun validate(age: Int) {
    if (age &lt; 0) throw IllegalArgumentException("Age cannot be negative")
}
</code></pre><ul><li><p><code inline="">throw</code> is an <strong>expression</strong> in Kotlin → can be used inline</p></li></ul><pre><code class="language-kotlin">val name = input ?: throw IllegalArgumentException("Name required")
</code></pre><hr><h2>3️⃣ Custom Exceptions</h2><h3>Define your own</h3><pre><code class="language-kotlin">class InvalidUserException(message: String) : Exception(message)
</code></pre><h3>Throw it</h3><pre><code class="language-kotlin">fun login(user: String) {
    if (user.isBlank()) throw InvalidUserException("User cannot be empty")
}
</code></pre><h3>Catch it</h3><pre><code class="language-kotlin">try {
    login("")
} catch (e: InvalidUserException) {
    println(e.message)
}
</code></pre><hr><h2>4️⃣ <code inline="">try</code> as an expression</h2><ul><li><p>Kotlin allows <code inline="">try</code> to <strong>return a value</strong></p></li></ul><pre><code class="language-kotlin">val result = try {
    10 / 2
} catch (e: Exception) {
    0
}
</code></pre><ul><li><p>Useful for concise error handling</p></li></ul><hr><h2>5️⃣ Best practices</h2><p>✅ Use <strong>specific exceptions</strong><br>✅ Use <strong><code inline="">throw</code> inline</strong> for validation<br>✅ Use <strong>custom exceptions</strong> for domain-specific errors<br>✅ Avoid catching <strong><code inline="">Exception</code></strong> blindly</p><hr><h2>6️⃣ Kotlin + Coroutines exceptions</h2><ul><li><p>In <code inline="">launch</code> → uncaught exceptions propagate to <code inline="">CoroutineExceptionHandler</code></p></li><li><p>In <code inline="">async</code> → exceptions are captured in <code inline="">Deferred</code> and must be handled with <code inline="">await()</code></p></li></ul><pre><code class="language-kotlin">val deferred = scope.async { throw Exception("Boom") }

try {
    deferred.await()
} catch (e: Exception) {
    println("Caught: ${e.message}")
}
</code></pre><hr><h2>Quick summary table</h2>
Keyword | Purpose
-- | --
try | Wrap risky code
catch | Handle exception
finally | Cleanup
throw | Explicitly raise exception
Custom exception | Domain-specific error

<hr><p>✅ Kotlin exception handling is simple: <strong>no checked exceptions, try/catch is expression, throw inline, custom exceptions easy</strong>.</p><hr><p>If you want, I can next combine <strong>all Kotlin advanced topics into a single cheat sheet</strong> with examples — from Generics → Delegation → Coroutines → Exception Handling. That will be like a <strong>master Kotlin reference</strong>.</p><p>Do you want me to do that?</p></body></html>