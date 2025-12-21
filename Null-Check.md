<html>
<head>

</head>
<body>


<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h1><b>Kotlin Null Safety Cheat Sheet</b></h1></span></p>
<p class="p4"><br></p>
<p class="p1">A clean, comprehensive Kotlin <span class="s1"><b>Null Safety</b></span> cheat-sheet — what it is, when to use it, and tiny examples you can remember easily 👌</p>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h2><b>🔐 Null Safety (Core Idea)</b></h2></span></p>
<p class="p4"><br></p>
<p class="p2"><span class="s2">In Kotlin, </span><b>null is not allowed by default</b><span class="s2">.</span></p>
<p class="p1">You must <span class="s1"><b>explicitly say</b></span> when something can be null.</p>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h2><b>1️⃣ Nullable Types (</b></h2><h2><b>?</b></h2><h2><b>)</b></h2></span></p>


<pre><code>var name: String = &quot;Praveen&quot;
// name = null ❌

var nickname: String? = null // ✅ nullable
nickname = &quot;PK&quot;</code></pre>


<p class="p1"><span class="s1">➡️ </span>String<span class="s1"> ≠ </span>String?</p>
<p class="p2">➡️ Compiler forces you to handle null safely.</p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h2><b>2️⃣ Safe Call Operator (</b></h2><h2><b>?.</b></h2><h2><b>)</b></h2></span></p>
<p class="p4"><br></p>
<p class="p5"><span class="s1">Calls a method </span><b>only if the object is not null</b><span class="s1">.</span></p>
<p class="p2">If null → result is <span class="s3">null</span>.</p>


<pre><code>val length = nickname?.length</code></pre>


<p class="p1">Equivalent to:</p>


<pre><code>val length = if (nickname != null) nickname.length else null</code></pre>


<p class="p1">✔️ No crash</p>
<p class="p1">✔️ Clean code</p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>3️⃣ Elvis Operator (</b></h2><h2><b>?:</b></h2><h2><b>)</b></h2></span></p>
<p class="p3"><br></p>
<p class="p4"><span class="s2">Provides a </span><b>default value when null</b><span class="s2">.</span></p>


<pre><code>val length = nickname?.length ?: 0</code></pre>


<p class="p1">➡️ Reads as:</p>
<p class="p2"><br></p>
<blockquote style="margin: 0.0px 0.0px 0.0px 15.0px; font: 16.0px '.AppleSystemUIFont'; color: #0e0e0e">“If nickname is not null, get length, else use 0”</blockquote>
<p class="p2"><br></p>
<p class="p1">Very common in production code 👍</p>
<p class="p4"><span class="s1"><hr></span></p>
<p class="p4"><span class="s1"><h2><b>4️⃣ Non-Null Assertion (</b></h2><h2><b>!!</b></h2><h2><b>) ⚠️</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1">Tells Kotlin:</p>
<p class="p2"><br></p>
<blockquote style="margin: 0.0px 0.0px 0.0px 15.0px; font: 16.0px '.AppleSystemUIFont'; color: #0e0e0e">“Trust me, this is NOT null”</blockquote>


<pre><code>val length = nickname!!.length</code></pre>


<p class="p1"><span class="s1">🚨 If </span><span class="s2">nickname</span><span class="s1"> is null → </span><b>NullPointerException</b><b></b></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1">Use </span><b>only when absolutely sure</b><span class="s1">:</span></p>
<p class="p3"><span class="s3"><ul><li>
<p class="p1">After validation</p>
</li><li>
<p class="p1">Legacy Java interop</p>
</li><li>
<p class="p1">Quick prototypes</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1"><b>Rule of thumb:</b><b></b></p>
<p class="p4">If you see <span class="s2">!!</span> often, rethink your design.</p>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h2><b>5️⃣ Scope Functions (Null-Safety Power Tools)</b></h2></span></p>
<p class="p2"><br></p>
<p class="p4">Scope functions help <span class="s4"><b>execute code only when object is available</b></span> and reduce boilerplate.</p>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h3><b>🔹<span class="Apple-converted-space"> </span></b></h3><h3><b>let</b></h3></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1">✔️ Best for </span><b>nullable objects</b><b></b></p>
<p class="p4">✔️ Executes only if not null</p>


<pre><code>nickname?.let {
    println(&quot;Nickname length: ${it.length}&quot;)
}</code></pre>


<p class="p1"><b>Use when:</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">You want to operate on a nullable object</p>
</li><li>
<p class="p1">You don’t want explicit null checks</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h3><b>🔹<span class="Apple-converted-space"> </span></b></h3><h3><b>run</b></h3></span></p>
<p class="p3"><br></p>
<p class="p4">✔️ Executes block and <span class="s2"><b>returns result</b><b></b></span></p>
<p class="p4">✔️ Often used with nullable objects</p>


<pre><code>val length = nickname?.run {
    length
} ?: 0</code></pre>


<p class="p1"><b>Use when:</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">You need to compute something</p>
</li><li>
<p class="p1">You want a return value</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h3><b>🔹<span class="Apple-converted-space"> </span></b></h3><h3><b>apply</b></h3></span></p>
<p class="p3"><br></p>
<p class="p1"><span class="s2">✔️ Used for </span><b>object configuration</b><b></b></p>
<p class="p4">✔️ Returns the object itself</p>


<pre><code>val user = User().apply {
    name = &quot;Praveen&quot;
    age = 30
}</code></pre>


<p class="p1"><b>Use when:</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Initializing or configuring an object</p>
</li><li>
<p class="p1">Builder-style code</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h3><b>🔹<span class="Apple-converted-space"> </span></b></h3><h3><b>also</b></h3></span></p>
<p class="p3"><br></p>
<p class="p4">✔️ Used for <span class="s2"><b>side effects</b></span> (logging, debugging)</p>
<p class="p4">✔️ Returns the object itself</p>


<pre><code>val list = mutableListOf(1, 2, 3)
    .also { println(&quot;Before add: $it&quot;) }
    .also { it.add(4) }</code></pre>


<p class="p1"><b>Use when:</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">You want to do something extra without changing flow</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h3><b>🔹<span class="Apple-converted-space"> </span></b></h3><h3><b>with</b></h3></span></p>
<p class="p3"><br></p>
<p class="p4">✔️ Non-extension function</p>
<p class="p4">✔️ No null safety by default</p>


<pre><code>with(user) {
    println(name)
    println(age)
}</code></pre>


<p class="p1"><b>Use when:</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Object is guaranteed non-null</p>
</li><li>
<p class="p1">You want cleaner access to properties</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>🧠 Quick Mental Model</b></h2></span></p>



Function | Null-safe | Returns
-- | -- | --
let | ✅ | Lambda result
run | ✅ | Lambda result
apply | ❌ | Object
also | ❌ | Object
with | ❌ | Lambda result




<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>✅ Best Practices</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">✔️ Prefer <span class="s1">?.let {}</span> over <span class="s1">!!</span></p>
</li><li>
<p class="p1">✔️ Use Elvis (<span class="s1">?:</span>) for defaults</p>
</li><li>
<p class="p1">✔️ Use <span class="s1">apply</span> for object setup</p>
</li><li>
<p class="p1">✔️ Use <span class="s1">also</span> for logging</p>
</li><li>
<p class="p1">✔️ Avoid <span class="s1">!!</span> in production code</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>📌 Next Topics (Optional)</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">If you want, next I can:</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Compare </span><b>scope functions side-by-side with one example</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Show </span><b>real Android / Compose null-safety patterns</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Give </span><b>interview-ready questions &amp; common traps</b><span class="s1"> 💡</span></p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p3">If you want, I can also:</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Split this into </span><b>multiple wiki pages</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Add </span><b>navigation links</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Convert it to </span><b>Markdown + diagrams</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Create a </span><b>full Kotlin Wiki index</b></p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p3">Just say the word 👌</p>

</body>
</html>