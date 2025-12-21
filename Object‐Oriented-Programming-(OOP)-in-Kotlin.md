<html>
<head>

</head>
<body>

<p class="p1">Nice, this fits perfectly as the <span class="s1"><b>next GitHub Wiki page</b></span> 👍</p>
<p class="p1">Below is <span class="s1"><b>clean GitHub-flavored Markdown</b></span>, structured the same way as your Null Safety page.</p>
<p class="p2"><span class="s2">You can </span><b>copy–paste directly into GitHub Wiki</b><span class="s2">.</span></p>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h1><b>Object-Oriented Programming (OOP) in Kotlin</b></h1></span></p>
<p class="p4"><br></p>
<p class="p1">This page covers <span class="s1"><b>core OOP concepts in Kotlin</b></span>, focusing on how classes, constructors, properties, and initialization work — with simple, memorable examples.</p>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h2><b>🧱 Classes &amp; Objects</b></h2></span></p>
<p class="p4"><br></p>
<p class="p3"><span class="s3"><h3><b>Class Declaration</b></h3></span></p>


<pre><code>class Person</code></pre>


<p class="p1">With properties:</p>


<pre><code>class Person(val name: String, var age: Int)</code></pre>


<p class="p1">Creating an object:</p>


<pre><code>val person = Person(&quot;Praveen&quot;, 30)</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>🏗️ Primary Constructor</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3"><span class="s2">Declared </span><b>in the class header</b><span class="s2">.</span></p>


<pre><code>class Person(val name: String, var age: Int)</code></pre>


<p class="p1">With constructor logic:</p>


<pre><code>class Person(val name: String, var age: Int) {
    init {
        println(&quot;Person created: $name&quot;)
    }
}</code></pre>


<p class="p1">✔️ Most common constructor</p>
<p class="p1">✔️ Concise and idiomatic Kotlin</p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>🧱 Secondary Constructors</b></h2></span></p>
<p class="p3"><br></p>
<p class="p4"><span class="s2">Used when </span><b>multiple ways to create an object</b><span class="s2"> are needed.</span></p>


<pre><code>class Person(val name: String) {

    var age: Int = 0

    constructor(name: String, age: Int) : this(name) {
        this.age = age
    }
}</code></pre>


<p class="p1">📌 Rules:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Must call the </span><b>primary constructor</b><b></b></p>
</li><li>
<p class="p1">Less common than primary constructors</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>🔁<span class="Apple-converted-space"> </span></b></h2><h2><b>init</b></h2><h2><b><span class="Apple-converted-space"> </span>Blocks</b></h2></span></p>
<p class="p3"><br></p>
<p class="p4"><span class="s2">Executed </span><b>immediately after the primary constructor</b><span class="s2">.</span></p>


<pre><code>class User(val username: String) {
    init {
        require(username.isNotBlank()) {
            &quot;Username cannot be empty&quot;
        }
    }
}</code></pre>


<p class="p1">✔️ Used for validation</p>
<p class="p1">✔️ Multiple <span class="s1">init</span> blocks are allowed (executed top-to-bottom)</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>📦 Properties (</b></h2><h2><b>val</b></h2><h2><b>,<span class="Apple-converted-space"> </span></b></h2><h2><b>var</b></h2><h2><b>)</b></h2></span></p>


<pre><code>class Car(
    val brand: String,   // read-only
    var speed: Int       // mutable
)</code></pre>


<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">val</span> → immutable</p>
</li><li>
<p class="p1"><span class="s1">var</span> → mutable</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>🔐 Getters and Setters</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">Kotlin provides <span class="s2"><b>default getters/setters</b></span> automatically.</p>
<p class="p2"><br></p>
<p class="p3">Custom getter:</p>


<pre><code>class Rectangle(val width: Int, val height: Int) {
    val area: Int
        get() = width * height
}</code></pre>


<p class="p1">Custom setter:</p>


<pre><code>class User {
    var age: Int = 0
        set(value) {
            field = if (value &gt;= 0) value else 0
        }
}</code></pre>


<p class="p1">📌 <span class="s1">field</span> refers to the backing field</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>⏳<span class="Apple-converted-space"> </span></b></h2><h2><b>lateinit</b></h2></span></p>
<p class="p3"><br></p>
<p class="p4"><span class="s3">Used for </span><b>non-null properties initialized later</b><span class="s3">.</span></p>


<pre><code>class Profile {
    lateinit var name: String

    fun setup() {
        name = &quot;Praveen&quot;
    }
}</code></pre>


<p class="p1">Rules:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Only for <span class="s1">var</span></p>
</li><li>
<p class="p1">Cannot be primitive types</p>
</li><li>
<p class="p1">Throws exception if accessed before initialization</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p1">Use case:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Android Views</p>
</li><li>
<p class="p1">Dependency injection</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>💤 Lazy Initialization (</b></h2><h2><b>lazy</b></h2><h2><b>)</b></h2></span></p>
<p class="p3"><br></p>
<p class="p4"><span class="s2">Property initialized </span><b>only when first accessed</b><span class="s2">.</span></p>


<pre><code>val database by lazy {
    connectToDatabase()
}</code></pre>


<p class="p1">✔️ Thread-safe by default</p>
<p class="p1">✔️ Uses <span class="s1">val</span> only</p>
<p class="p2"><br></p>
<p class="p1">Use when:</p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">Object creation is expensive</p>
</li><li>
<p class="p1">Value may not be needed immediately</p>
</li></ul></span></p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h2><b>🧠<span class="Apple-converted-space"> </span></b></h2><h2><b>lateinit</b></h2><h2><b><span class="Apple-converted-space"> </span>vs<span class="Apple-converted-space"> </span></b></h2><h2><b>lazy</b></h2></span></p>



Feature | lateinit | lazy
-- | -- | --
Works with | var | val
Nullable | ❌ | ❌
Init timing | Manual | First access
Thread-safe | ❌ | ✅ (default)
Common use | Android views | Heavy objects




<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>✅ Best Practices</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">✔️ Prefer </span><b>primary constructors</b><b></b></p>
</li><li>
<p class="p1">✔️ Use <span class="s1">init</span> for validation logic</p>
</li><li>
<p class="p1">✔️ Use <span class="s1">val</span> whenever possible</p>
</li><li>
<p class="p1">✔️ Use <span class="s1">lateinit</span> for DI &amp; Android views</p>
</li><li>
<p class="p1">✔️ Use <span class="s1">lazy</span> for expensive initialization</p>
</li><li>
<p class="p1">❌ Avoid complex secondary constructors</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>📌 Next Topics (Suggested)</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">Inheritance &amp; Polymorphism</p>
</li><li>
<p class="p1">Data classes</p>
</li><li>
<p class="p1">Sealed &amp; Enum classes</p>
</li><li>
<p class="p1">Visibility modifiers</p>
</li><li>
<p class="p1">Interfaces vs Abstract classes</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p2">If you want next, I can:</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">Keep building this into a <span class="s1"><b>full Kotlin Wiki</b><b></b></span></p>
</li><li>
<p class="p1"><span class="s1">Add </span><b>UML-style diagrams</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Create </span><b>interview-focused OOP questions</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Convert this into </span><b>Android-specific examples</b></p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p2">Just tell me 👍</p>

</body>
</html>