<html>
<head>

</head>
<body>

<p class="p1">Perfect — this naturally follows <span class="s1"><b>Visibility Modifiers</b></span> in your Kotlin Wiki 👍</p>
<p class="p2"><span class="s2">Below is </span><b>clean, GitHub-flavored Markdown</b><span class="s2">, ready to </span><b>copy–paste into a GitHub Wiki page</b><span class="s2">.</span></p>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h1><b>Inheritance in Kotlin</b></h1></span></p>
<p class="p4"><br></p>
<p class="p1">Inheritance allows a class to <span class="s1"><b>reuse, extend, or modify behavior</b></span> from another class.</p>
<p class="p2"><span class="s2">Kotlin makes inheritance </span><b>explicit and safe by default</b><span class="s2">.</span></p>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h2><b>🔓<span class="Apple-converted-space"> </span></b></h2><h2><b>open</b></h2><h2><b><span class="Apple-converted-space"> </span>Classes</b></h2></span></p>
<p class="p4"><br></p>
<p class="p2"><span class="s2">In Kotlin, </span><b>classes are final by default</b><span class="s2">.</span></p>
<p class="p1">To allow inheritance, you must mark a class as <span class="s4">open</span>.</p>


<pre><code>open class Animal {
    fun eat() {
        println(&quot;Animal is eating&quot;)
    }
}</code></pre>


<p class="p1">Extending the class:</p>


<pre><code>class Dog : Animal() {
    fun bark() {
        println(&quot;Dog is barking&quot;)
    }
}</code></pre>


<p class="p1">📌 Notes:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Without <span class="s1">open</span>, inheritance is <span class="s2"><b>not allowed</b><b></b></span></p>
</li><li>
<p class="p1">Encourages controlled extensibility</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>🧱 Abstract Classes</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1">Abstract classes:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Cannot be instantiated</p>
</li><li>
<p class="p1">Can contain <span class="s1"><b>abstract</b></span> and <span class="s1"><b>concrete</b></span> members</p>
</li></ul></span></p>


<pre><code>abstract class Shape {
    abstract fun area(): Double

    fun description() {
        println(&quot;This is a shape&quot;)
    }
}</code></pre>


<p class="p1">Subclass implementation:</p>


<pre><code>class Circle(private val radius: Double) : Shape() {
    override fun area(): Double = Math.PI * radius * radius
}</code></pre>


<p class="p1">Use when:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">You want to share behavior</p>
</li><li>
<p class="p1">Subclasses must implement specific functionality</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>🔁 Overriding Methods</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1">To override a function:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Base function must be <span class="s1">open</span></p>
</li><li>
<p class="p1">Subclass must use <span class="s1">override</span></p>
</li></ul></span></p>


<pre><code>open class Animal {
    open fun sound() {
        println(&quot;Animal makes a sound&quot;)
    }
}

class Cat : Animal() {
    override fun sound() {
        println(&quot;Meow&quot;)
    }
}</code></pre>


<p class="p1">📌 <span class="s1">override</span> is <span class="s2"><b>mandatory</b></span> (prevents accidental overrides)</p>
<p class="p2"><span class="s3"><hr></span></p>
<p class="p2"><span class="s3"><h2><b>🔁 Overriding Properties</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1">Properties can also be overridden.</p>


<pre><code>open class Vehicle {
    open val wheels: Int = 4
}

class Bike : Vehicle() {
    override val wheels: Int = 2
}</code></pre>


<p class="p1">Rules:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><span class="s1">val</span> → can be overridden by <span class="s1">val</span> or <span class="s1">var</span></p>
</li><li>
<p class="p1"><span class="s1">var</span> → can be overridden <span class="s2"><b>only by </b><b>var</b></span></p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>🧬<span class="Apple-converted-space"> </span></b></h2><h2><b>super</b></h2><h2><b><span class="Apple-converted-space"> </span>Keyword</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1">Used to access:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Parent class functions</p>
</li><li>
<p class="p1">Parent class properties</p>
</li><li>
<p class="p1">Parent class constructors</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s1"><h3><b>Calling parent method</b></h3></span></p>


<pre><code>open class Animal {
    open fun sound() {
        println(&quot;Animal sound&quot;)
    }
}

class Dog : Animal() {
    override fun sound() {
        super.sound()
        println(&quot;Dog barks&quot;)
    }
}</code></pre>


<p class="p1"><span class="s1"><h3><b>Accessing parent property</b></h3></span></p>


<pre><code>open class Person {
    open val role = &quot;Human&quot;
}

class Employee : Person() {
    override val role = &quot;Employee&quot;
}</code></pre>


<p class="p1"><span class="s1"><h3><b>Calling parent constructor</b></h3></span></p>


<pre><code>open class User(val name: String)

class Admin(name: String) : User(name)</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>🧠 Inheritance Rules (Quick Summary)</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">Classes are <span class="s1">final</span> by default</p>
</li><li>
<p class="p1">Use <span class="s1">open</span> to allow inheritance</p>
</li><li>
<p class="p1">Use <span class="s1">abstract</span> when behavior must be implemented</p>
</li><li>
<p class="p1"><span class="s1">override</span> is mandatory</p>
</li><li>
<p class="p1">Use <span class="s1">super</span> to access parent members</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>⚠️ Kotlin vs Java (Quick Comparison)</b></h2></span></p>



Feature | Kotlin | Java
-- | -- | --
Classes open by default | ❌ | ✅
Mandatory override | ✅ | ❌
Multiple inheritance | ❌ (classes) | ❌
Interfaces with methods | ✅ | ✅




<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>✅ Best Practices</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">✔️ Prefer </span><b>composition over inheritance</b><b></b></p>
</li><li>
<p class="p1">✔️ Keep base classes small and focused</p>
</li><li>
<p class="p1">✔️ Use <span class="s1">abstract</span> when enforcing behavior</p>
</li><li>
<p class="p1">✔️ Mark members <span class="s1">open</span> intentionally</p>
</li><li>
<p class="p1">❌ Avoid deep inheritance hierarchies</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>📌 Next Topics (Suggested)</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">Interfaces vs Abstract Classes</p>
</li><li>
<p class="p1">Polymorphism</p>
</li><li>
<p class="p1">Data Classes</p>
</li><li>
<p class="p1">Sealed Classes &amp; Enums</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p2">If you want, I can:</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Add </span><b>Android-specific inheritance examples</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Create </span><b>interview Q&amp;A + trick questions</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Show </span><b>composition vs inheritance</b><span class="s1"> side-by-side</span></p>
</li><li>
<p class="p1"><span class="s1">Build a </span><b>visual inheritance diagram</b></p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p2">Just say 👍</p>

</body>
</html>