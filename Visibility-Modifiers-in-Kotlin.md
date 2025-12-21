<html>
<head>

</head>
<body>

<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h1><b>Visibility Modifiers in Kotlin</b></h1></span></p>
<p class="p4"><br></p>
<p class="p2"><span class="s2">Visibility modifiers control </span><b>where a class, property, or function can be accessed from</b><span class="s2">.</span></p>
<p class="p1">Kotlin keeps this simple and safer compared to Java.</p>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h2><b>🔓<span class="Apple-converted-space"> </span></b></h2><h2><b>public</b></h2><h2><b><span class="Apple-converted-space"> </span>(Default)</b></h2></span></p>
<p class="p4"><br></p>
<p class="p2"><span class="s2">Accessible </span><b>from anywhere</b><span class="s2">.</span></p>


<pre><code>class User {
    public val name: String = &quot;Praveen&quot;
}</code></pre>


<p class="p1">📌 Notes:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><span class="s1">public</span> is the <span class="s2"><b>default</b></span> visibility in Kotlin</p>
</li><li>
<p class="p1"><span class="s1">You usually </span><b>don’t need to write it explicitly</b></p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p1">Use when:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">API is meant to be used everywhere</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>🔒<span class="Apple-converted-space"> </span></b></h2><h2><b>private</b></h2></span></p>
<p class="p3"><br></p>
<p class="p4"><span class="s2">Accessible </span><b>only within the same scope</b><span class="s2">.</span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s1"><h3><b>Inside a class</b></h3></span></p>


<pre><code>class BankAccount {

    private var balance: Double = 0.0

    fun deposit(amount: Double) {
        balance += amount
    }
}</code></pre>


<p class="p1"><span class="s1"><h3><b>Top-level<span class="Apple-converted-space"> </span></b></h3><h3><b>private</b></h3></span></p>


<pre><code>private fun helperFunction() {
    println(&quot;Only visible in this file&quot;)
}</code></pre>


<p class="p1">Use when:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Implementation details should be hidden</p>
</li><li>
<p class="p1">You want strong encapsulation</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>🛡️<span class="Apple-converted-space"> </span></b></h2><h2><b>protected</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1">Accessible in:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><span class="s1">The </span><b>declaring class</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Its </span><b>subclasses</b></p>
</li></ul></span></p>


<pre><code>open class Animal {
    protected fun makeSound() {
        println(&quot;Animal sound&quot;)
    }
}

class Dog : Animal() {
    fun bark() {
        makeSound() // ✅ allowed
    }
}</code></pre>


<p class="p1">📌 Notes:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><span class="s1"><b>Not accessible</b></span> outside the inheritance hierarchy</p>
</li><li>
<p class="p1"><span class="s1">Cannot be used for </span><b>top-level declarations</b></p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p1">Use when:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">You want subclasses to access internals</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>📦<span class="Apple-converted-space"> </span></b></h2><h2><b>internal</b></h2></span></p>
<p class="p3"><br></p>
<p class="p4"><span class="s2">Accessible </span><b>within the same module</b><span class="s2">.</span></p>


<pre><code>internal class Logger {
    fun log(message: String) {
        println(message)
    }
}</code></pre>


<p class="p1">📌 What is a <i>module</i>?</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">An IntelliJ / Android Studio module</p>
</li><li>
<p class="p1">A Gradle project</p>
</li><li>
<p class="p1">A library artifact (JAR/AAR)</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p1">Use when:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Exposing APIs </span><b>only inside your module</b><b></b></p>
</li><li>
<p class="p1">Common in Android libraries</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>🧠 Visibility Summary Table</b></h2></span></p>



Modifier | Same File | Same Class | Subclass | Same Module | Everywhere
-- | -- | -- | -- | -- | --
public | ✅ | ✅ | ✅ | ✅ | ✅
internal | ✅ | ✅ | ✅ | ✅ | ❌
protected | ❌ | ✅ | ✅ | ❌ | ❌
private | ✅ | ✅ | ❌ | ❌ | ❌




<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>⚠️ Kotlin vs Java (Quick Note)</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Kotlin’s </span><span class="s2">internal</span><span class="s1"> </span><b>does not exist in Java</b><b></b></p>
</li><li>
<p class="p1">Java <span class="s1">protected</span> is <span class="s2"><b>more permissive</b></span> than Kotlin’s</p>
</li><li>
<p class="p1"><span class="s1">Kotlin encourages </span><b>tighter encapsulation by default</b></p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>✅ Best Practices</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">✔️ Use <span class="s1">private</span> by default</p>
</li><li>
<p class="p1">✔️ Expose only what’s necessary</p>
</li><li>
<p class="p1">✔️ Prefer <span class="s1">internal</span> for library/module APIs</p>
</li><li>
<p class="p1">✔️ Use <span class="s1">protected</span> sparingly</p>
</li><li>
<p class="p1">❌ Avoid making everything <span class="s1">public</span></p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>📌 Next Topics (Suggested)</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">Inheritance &amp; Polymorphism</p>
</li><li>
<p class="p1">Interfaces vs Abstract Classes</p>
</li><li>
<p class="p1">Data Classes</p>
</li><li>
<p class="p1">Sealed Classes &amp; Enums</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p2">If you want, I can:</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Add </span><b>Android-specific visibility examples</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Create </span><b>interview trick questions</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Build a </span><b>one-page Kotlin access-control cheat sheet</b><b></b></p>
</li><li>
<p class="p1">Link this page with others in your Wiki</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p2">Just say 👍</p>

</body>
</html>