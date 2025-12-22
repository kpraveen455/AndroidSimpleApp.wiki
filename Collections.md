<html><head></head><body><p>Nice, this is where Kotlin really starts to feel <em>fun</em> 😄<br>Let’s go step-by-step: <strong>Collections first</strong>, then we’ll naturally slide into <strong>functional programming</strong> (because in Kotlin, they’re best friends).</p><hr><h1>Collections in Kotlin</h1><h2>1️⃣ Arrays</h2><h3>👉 What they are</h3><p>Fixed-size collection of elements of the <strong>same type</strong>.</p><h3>🧪 Create arrays</h3><pre><code class="language-kotlin">val numbers = arrayOf(1, 2, 3)
val names = arrayOf("A", "B")
</code></pre><h3>Primitive arrays (more efficient)</h3><pre><code class="language-kotlin">val ints = intArrayOf(1, 2, 3)
val doubles = doubleArrayOf(1.0, 2.0)
</code></pre><h3>Access / modify</h3><pre><code class="language-kotlin">println(numbers[0])
numbers[1] = 10
</code></pre><h3>🧠 When to use</h3><ul><li><p>Interop with Java</p></li><li><p>Performance-critical cases</p></li><li><p>Fixed size data</p></li></ul><hr><h2>2️⃣ Lists</h2><h3>👉 Ordered collection (allows duplicates)</h3><h3>Immutable <code inline="">List</code></h3><pre><code class="language-kotlin">val list = listOf(1, 2, 3)
// list.add(4) ❌ not allowed
</code></pre><h3>Mutable <code inline="">MutableList</code></h3><pre><code class="language-kotlin">val mutableList = mutableListOf(1, 2, 3)
mutableList.add(4)
mutableList.remove(2)
</code></pre><h3>Access</h3><pre><code class="language-kotlin">println(list[0])
</code></pre><h3>🧠 Kotlin best practice</h3><p>👉 <strong>Prefer <code inline="">List</code> over <code inline="">MutableList</code></strong><br>(Makes code safer and predictable)</p><hr><h2>3️⃣ Sets</h2><h3>👉 Unordered collection of <strong>unique</strong> elements</h3><h3>Immutable <code inline="">Set</code></h3><pre><code class="language-kotlin">val set = setOf(1, 2, 2, 3)
println(set) // [1, 2, 3]
</code></pre><h3>Mutable <code inline="">MutableSet</code></h3><pre><code class="language-kotlin">val mutableSet = mutableSetOf(1, 2)
mutableSet.add(3)
</code></pre><h3>🧠 When to use</h3><ul><li><p>Avoid duplicates</p></li><li><p>Membership checks (<code inline="">contains</code>) are fast</p></li></ul><hr><h2>4️⃣ Maps</h2><h3>👉 Key-value pairs</h3><h3>Immutable <code inline="">Map</code></h3><pre><code class="language-kotlin">val map = mapOf(
    "IN" to "India",
    "US" to "USA"
)
</code></pre><h3>Mutable <code inline="">MutableMap</code></h3><pre><code class="language-kotlin">val mutableMap = mutableMapOf&lt;String, Int&gt;()
mutableMap["age"] = 30
mutableMap["age"] = 31
</code></pre><h3>Access</h3><pre><code class="language-kotlin">val age = mutableMap["age"]        // Int?
val safeAge = mutableMap["age"] ?: 0
</code></pre><hr><h2>Functional Programming with Collections ✨</h2><p>This is where Kotlin shines.</p><hr><h2>🔹 <code inline="">forEach</code></h2><pre><code class="language-kotlin">list.forEach {
    println(it)
}
</code></pre><hr><h2>🔹 <code inline="">map</code> (transform)</h2><pre><code class="language-kotlin">val squares = list.map { it * it }
</code></pre><hr><h2>🔹 <code inline="">filter</code></h2><pre><code class="language-kotlin">val evens = list.filter { it % 2 == 0 }
</code></pre><hr><h2>🔹 <code inline="">find</code> / <code inline="">firstOrNull</code></h2><pre><code class="language-kotlin">val firstEven = list.firstOrNull { it % 2 == 0 }
</code></pre><hr><h2>🔹 <code inline="">any</code>, <code inline="">all</code>, <code inline="">none</code></h2><pre><code class="language-kotlin">list.any { it &gt; 5 }
list.all { it &gt; 0 }
list.none { it &lt; 0 }
</code></pre><hr><h2>🔹 <code inline="">groupBy</code></h2><pre><code class="language-kotlin">val grouped = listOf("apple", "ant", "ball")
    .groupBy { it.first() }

// {a=[apple, ant], b=[ball]}
</code></pre><hr><h2>🔹 <code inline="">associateBy</code></h2><pre><code class="language-kotlin">val users = listOf(User(1, "A"), User(2, "B"))
val mapById = users.associateBy { it.id }
</code></pre><hr><h2>Mutable vs Immutable (VERY important)</h2><pre><code class="language-kotlin">val list: List&lt;Int&gt; = mutableListOf(1, 2, 3)
</code></pre><p>✔ Reference is immutable<br>✔ Underlying list may still be mutable</p><p>👉 Kotlin encourages <strong>read-only views</strong></p><hr><h2>Performance tip 🚀</h2><ul><li><p><code inline="">map</code>, <code inline="">filter</code> create <strong>new collections</strong></p></li><li><p>For large collections → consider:</p></li></ul><pre><code class="language-kotlin">list.asSequence()
    .map { it * 2 }
    .filter { it &gt; 10 }
    .toList()
</code></pre><p>Lazy execution = better performance</p><hr><h2>Quick Comparison Table</h2>
Type | Ordered | Duplicates | Mutable
-- | -- | -- | --
Array | ✅ | ✅ | ✅
List | ✅ | ✅ | Optional
Set | ❌ | ❌ | Optional
Map | ❌ | Keys unique | Optional

<hr><h2>Interview one-liners 🎯</h2><ul><li><p>Prefer <strong>immutable collections</strong></p></li><li><p><code inline="">map</code> transforms, <code inline="">filter</code> selects</p></li><li><p><code inline="">Set</code> ensures uniqueness</p></li><li><p><code inline="">Map</code> lookup returns nullable value</p></li><li><p>Use <code inline="">Sequence</code> for large chains</p></li></ul><hr><p>If you want, next we can:</p><ul><li><p>Deep dive into <strong>Sequences vs Collections</strong></p></li><li><p>Cover <strong>fold / reduce / flatMap</strong></p></li><li><p>Do <strong>Android-specific collection examples</strong></p></li></ul><p>Just say 👍</p></body></html>