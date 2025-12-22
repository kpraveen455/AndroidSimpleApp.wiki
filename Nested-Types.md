<html><head></head><body><p>Nice, this is an important Kotlin topic and <strong>easy to get subtly wrong</strong> 👌<br>Let’s break <strong>Nested vs Inner classes</strong> in a way that actually sticks.</p><hr><h1>Nested Types in Kotlin</h1><h2>1️⃣ Nested Class (default)</h2><h3>👉 What it is</h3><p>A class <strong>defined inside another class</strong>, but <strong>does NOT hold a reference</strong> to the outer class.</p><p>Think of it like <strong>Java’s static nested class</strong>.</p><h3>🧠 Key points</h3><ul><li><p>❌ No access to outer class members</p></li><li><p>✅ More memory-efficient</p></li><li><p>✅ Default behavior in Kotlin</p></li></ul><h3>🧪 Example</h3><pre><code class="language-kotlin">class Outer {
    private val outerValue = 10

    class Nested {
        fun print() {
            // ❌ Cannot access outerValue
            println("Inside Nested")
        }
    }
}
</code></pre><h3>🧠 Usage</h3><pre><code class="language-kotlin">val nested = Outer.Nested()
nested.print()
</code></pre><hr><h2>2️⃣ Inner Class</h2><h3>👉 What it is</h3><p>A nested class that <strong>HAS access to the outer class instance</strong>.</p><p>You must explicitly mark it with <code inline="">inner</code>.</p><h3>🧠 Key points</h3><ul><li><p>✅ Holds reference to outer class</p></li><li><p>✅ Can access outer class properties and functions</p></li><li><p>❌ Slightly more memory usage</p></li></ul><h3>🧪 Example</h3><pre><code class="language-kotlin">class Outer {
    private val outerValue = 10

    inner class Inner {
        fun print() {
            println(outerValue) // ✅ Access allowed
        }
    }
}
</code></pre><h3>🧠 Usage</h3><pre><code class="language-kotlin">val outer = Outer()
val inner = outer.Inner()
inner.print()
</code></pre><hr><h2>Accessing Outer Members Explicitly</h2><p>If names clash, use <code inline="">this@Outer</code>:</p><pre><code class="language-kotlin">class Outer {
    val value = 5

    inner class Inner {
        val value = 10

        fun show() {
            println(this.value)        // 10
            println(this@Outer.value)  // 5
        }
    }
}
</code></pre><hr><h2>When to use what?</h2><h3>✅ Use <strong>Nested class</strong> when:</h3><ul><li><p>Class is <strong>logically grouped</strong></p></li><li><p>Doesn’t need outer state</p></li><li><p>Utility/helper behavior</p></li></ul><p>📌 Example:</p><pre><code class="language-kotlin">class NetworkResponse {
    data class Success(val data: String)
    data class Error(val message: String)
}
</code></pre><hr><h3>✅ Use <strong>Inner class</strong> when:</h3><ul><li><p>Needs access to outer class state</p></li><li><p>Models a <strong>part-of</strong> relationship</p></li></ul><p>📌 Example:</p><pre><code class="language-kotlin">class RecyclerAdapter {
    inner class ViewHolder {
        fun bind() {
            // uses adapter data
        }
    }
}
</code></pre><hr><h2>Quick Comparison</h2>
Feature | Nested | Inner
-- | -- | --
Access outer members | ❌ No | ✅ Yes
Holds outer reference | ❌ No | ✅ Yes
Default in Kotlin | ✅ Yes | ❌ No
Similar to Java | static | non-static

<hr><h2>Common Interview Traps 🚨</h2><p>❓ <em>“Are nested classes inner by default in Kotlin?”</em><br>➡️ ❌ No. Nested classes are <strong>static by default</strong>.</p><p>❓ <em>“Why does Kotlin force <code inline="">inner</code> keyword?”</em><br>➡️ To avoid <strong>accidental memory leaks</strong> and make outer references explicit.</p><hr><h2>One-liner for interviews</h2><blockquote><p><strong>A nested class in Kotlin is static by default, while an inner class holds a reference to the outer class and must be explicitly declared using the <code inline="">inner</code> keyword.</strong></p></blockquote><p>If you want, next we can:</p><ul><li><p>See <strong>Android memory-leak examples</strong> with inner classes</p></li><li><p>Compare <strong>nested vs sealed classes</strong></p></li><li><p>Do <strong>Kotlin interview Q&amp;A</strong> on nested types</p></li></ul><p>Just tell me 👍</p></body></html>