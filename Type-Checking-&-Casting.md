<html><head></head><body><p>Perfect, this is one of Kotlin’s <em>quiet superpowers</em> 💪<br>Let’s walk through <strong>Type Checking &amp; Casting</strong> in a way that feels natural and interview-ready.</p><hr><h1>Type Checking &amp; Casting in Kotlin</h1><h2>1️⃣ <code inline="">is</code> / <code inline="">!is</code> (Type checks)</h2><h3>👉 What it does</h3><p>Checks <strong>type at runtime</strong> (like <code inline="">instanceof</code> in Java).</p><h3>🧪 Example</h3><pre><code class="language-kotlin">fun printLength(value: Any) {
    if (value is String) {
        println(value.length)
    }
}
</code></pre><h3><code inline="">!is</code> → NOT of a type</h3><pre><code class="language-kotlin">if (value !is Int) {
    println("Not an Int")
}
</code></pre><p>✔ Cleaner<br>✔ Safer<br>✔ No explicit casting needed</p><hr><h2>2️⃣ Smart Casts (Kotlin magic ✨)</h2><h3>👉 What it is</h3><p>After a successful <code inline="">is</code> check, Kotlin <strong>automatically casts</strong> the variable to that type.</p><p>You don’t write the cast — the compiler does.</p><h3>🧪 Example</h3><pre><code class="language-kotlin">if (value is String) {
    // value is automatically treated as String
    println(value.uppercase())
}
</code></pre><h3>Works with:</h3><ul><li><p><code inline="">if</code></p></li><li><p><code inline="">when</code></p></li><li><p><code inline="">&amp;&amp;</code> / <code inline="">||</code></p></li><li><p><code inline="">while</code></p></li></ul><h3>🧪 <code inline="">when</code> example</h3><pre><code class="language-kotlin">fun handle(input: Any) {
    when (input) {
        is Int -&gt; println(input + 1)
        is String -&gt; println(input.length)
        is Boolean -&gt; println(input.not())
    }
}
</code></pre><hr><h2>When smart casts do NOT work 🚨</h2><p>Smart casts require the variable to be <strong>stable</strong>.</p><h3>❌ Mutable variable</h3><pre><code class="language-kotlin">var value: Any = "Hello"

if (value is String) {
    // ❌ Compiler error: smart cast not possible
    println(value.length)
}
</code></pre><p>Why? Because <code inline="">value</code> could change.</p><h3>❌ Open properties / custom getters</h3><pre><code class="language-kotlin">open class Test {
    open val data: Any
}
</code></pre><hr><h3>✅ Fix: use <code inline="">val</code></h3><pre><code class="language-kotlin">val value: Any = "Hello"

if (value is String) {
    println(value.length) // works
}
</code></pre><hr><h2>3️⃣ Explicit Cast <code inline="">as</code></h2><h3>👉 What it does</h3><p>Forcefully casts a type.</p><h3>🧪 Example</h3><pre><code class="language-kotlin">val value: Any = "Kotlin"
val text = value as String
</code></pre><h3>🚨 Dangerous</h3><pre><code class="language-kotlin">val value: Any = 10
val text = value as String // ❌ ClassCastException
</code></pre><p>Use only when you are <strong>100% sure</strong>.</p><hr><h2>4️⃣ Safe Cast <code inline="">as?</code> (Recommended)</h2><h3>👉 What it does</h3><p>Attempts a cast and returns <code inline="">null</code> if it fails.</p><h3>🧪 Example</h3><pre><code class="language-kotlin">val value: Any = 10
val text: String? = value as? String
println(text) // null
</code></pre><h3>Common pattern</h3><pre><code class="language-kotlin">val length = (value as? String)?.length ?: 0
</code></pre><p>✔ No crash<br>✔ Null-safe<br>✔ Idiomatic Kotlin</p><hr><h2>Real-world Android example 📱</h2><pre><code class="language-kotlin">fun handleState(state: UiState) {
    when (state) {
        is UiState.Success -&gt; showData(state.data)
        is UiState.Error -&gt; showError(state.message)
    }
}
</code></pre><p>Here:</p><ul><li><p><code inline="">is</code> → type check</p></li><li><p>Smart cast → no manual cast needed</p></li></ul><hr><h2>Quick Comparison Table</h2>
Feature | Behavior | Safe
-- | -- | --
is | Type check | ✅
!is | Negative type check | ✅
Smart cast | Auto cast by compiler | ✅
as | Force cast | ❌
as? | Safe cast (null on fail) | ✅

<hr><h2>Interview-ready one-liners 🎯</h2><ul><li><p><strong><code inline="">is</code></strong> checks the type and enables smart casting.</p></li><li><p><strong>Smart casts</strong> work only with stable variables (<code inline="">val</code>).</p></li><li><p><strong><code inline="">as</code></strong> throws <code inline="">ClassCastException</code> if wrong.</p></li><li><p><strong><code inline="">as?</code></strong> returns <code inline="">null</code> instead of crashing.</p></li></ul><hr><p>If you want, next we can:</p><ul><li><p>Connect this with <strong>sealed classes &amp; exhaustive when</strong></p></li><li><p>Show <strong>null-safety + casting patterns</strong></p></li><li><p>Do <strong>tricky interview questions</strong> on smart casts</p></li></ul><p>Just say 👍</p></body></html>