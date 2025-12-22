<html><head></head><body><p>Great choice — <strong>extensions</strong> are one of Kotlin’s most loved features, and they’re deceptively simple 😄<br>Let’s go from <strong>concept → rules → real examples → pitfalls</strong>.</p><hr><h1>Extensions in Kotlin</h1><hr><h2>1️⃣ Extension Functions</h2><h3>👉 What they are</h3><p>Functions that let you <strong>add behavior to an existing class</strong> <em>without</em>:</p><ul><li><p>inheriting from it</p></li><li><p>modifying its source code</p></li></ul><p>They are resolved <strong>statically</strong>, not dynamically.</p><hr><h3>Basic syntax</h3><pre><code class="language-kotlin">fun String.isEmail(): Boolean {
    return contains("@") &amp;&amp; contains(".")
}
</code></pre><h3>Usage</h3><pre><code class="language-kotlin">println("test@gmail.com".isEmail())
</code></pre><p>Looks like a member function, but it’s <strong>not</strong>.</p><hr><h2><code inline="">this</code> inside extension</h2><pre><code class="language-kotlin">fun String.lastChar(): Char {
    return this[length - 1]
}
</code></pre><p><code inline="">this</code> → receiver object</p><hr><h2>Extension on nullable receiver</h2><pre><code class="language-kotlin">fun String?.orEmptySafe(): String {
    return this ?: ""
}
</code></pre><p>Usage:</p><pre><code class="language-kotlin">val name: String? = null
println(name.orEmptySafe())
</code></pre><hr><h2>Extension Functions vs Member Functions 🚨</h2><h3>Member always wins</h3><pre><code class="language-kotlin">class Test {
    fun print() = "member"
}

fun Test.print() = "extension"

println(Test().print()) // member
</code></pre><p>🧠 Extensions do <strong>NOT</strong> override members.</p><hr><h2>Static dispatch (very important)</h2><pre><code class="language-kotlin">open class Parent
class Child : Parent()

fun Parent.say() = "Parent"
fun Child.say() = "Child"

val obj: Parent = Child()
println(obj.say()) // Parent
</code></pre><p>Why?<br>➡️ Extensions are resolved <strong>at compile time</strong>.</p><hr><h2>2️⃣ Extension Properties</h2><h3>👉 What they are</h3><p>Properties added to a class <strong>without backing fields</strong>.</p><h3>Syntax</h3><pre><code class="language-kotlin">val String.wordCount: Int
    get() = this.split(" ").size
</code></pre><p>Usage:</p><pre><code class="language-kotlin">println("Kotlin is awesome".wordCount)
</code></pre><hr><h3>❌ No backing field</h3><pre><code class="language-kotlin">var String.test: Int = 0 // ❌ NOT allowed
</code></pre><p>Why?<br>Extensions <strong>cannot store state</strong>.</p><hr><h2>Extension Properties on nullable types</h2><pre><code class="language-kotlin">val String?.lengthSafe: Int
    get() = this?.length ?: 0
</code></pre><hr><h2>Practical Android examples 📱</h2><h3>View extensions</h3><pre><code class="language-kotlin">fun View.visible() {
    visibility = View.VISIBLE
}

fun View.gone() {
    visibility = View.GONE
}
</code></pre><p>Usage:</p><pre><code class="language-kotlin">button.visible()
</code></pre><hr><h3>Context extension</h3><pre><code class="language-kotlin">fun Context.toast(msg: String) {
    Toast.makeText(this, msg, Toast.LENGTH_SHORT).show()
}
</code></pre><hr><h2>Companion object extensions</h2><pre><code class="language-kotlin">class Utils {
    companion object
}

fun Utils.Companion.log(msg: String) {
    println(msg)
}
</code></pre><p>Usage:</p><pre><code class="language-kotlin">Utils.log("Hello")
</code></pre><hr><h2>When to use extensions ✅</h2><ul><li><p>Utility/helper functions</p></li><li><p>Cleaner APIs</p></li><li><p>Domain-specific language (DSL)</p></li><li><p>Avoid utility classes</p></li></ul><hr><h2>When NOT to use extensions ❌</h2><ul><li><p>When behavior depends on internal state</p></li><li><p>When polymorphism is required</p></li><li><p>When it hides important logic</p></li></ul><hr><h2>Common mistakes 🚨</h2><p>❌ Thinking extensions override methods<br>❌ Expecting dynamic dispatch<br>❌ Overusing extensions everywhere<br>❌ Storing state in extension properties</p><hr><h2>Interview-ready one-liners 🎯</h2><ul><li><p>Extensions add behavior without inheritance</p></li><li><p>They are <strong>statically dispatched</strong></p></li><li><p>Member functions always take precedence</p></li><li><p>Extension properties have no backing fields</p></li><li><p>Extensions don’t actually modify the class</p></li></ul><hr><h2>Quick comparison</h2>
Feature | Extension
-- | --
Modifies class | ❌ No
Inheritance needed | ❌ No
Polymorphic | ❌ No
Compile-time resolution | ✅ Yes

<hr><p>If you want next:</p><ul><li><p>Scope functions (<code inline="">let</code>, <code inline="">apply</code>, <code inline="">run</code>, <code inline="">also</code>, <code inline="">with</code>)</p></li><li><p>Inline extensions &amp; performance</p></li><li><p>Extension pitfalls in large codebases</p></li></ul><p>Just say 👍</p></body></html>