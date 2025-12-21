<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    
    
</head>
<body>

<h1>🔐 Kotlin Null Safety Cheat Sheet</h1>

<h2>Nullable Types</h2>
<pre><code>var name: String = "Praveen"
// name = null ❌

var nickname: String? = null // ✅
</code></pre>

<h2>Safe Call (?.)</h2>
<pre><code>val length = nickname?.length
</code></pre>

<h2>Elvis Operator (?:)</h2>
<pre><code>val length = nickname?.length ?: 0
</code></pre>

<h2>Non-Null Assertion (!!)</h2>
<pre><code>val length = nickname!!.length // ⚠️ can crash
</code></pre>

<h2>Scope Functions</h2>

<h3>let</h3>
<pre><code>nickname?.let {
    println(it.length)
}
</code></pre>

<h3>run</h3>
<pre><code>val length = nickname?.run {
    length
} ?: 0
</code></pre>

<h3>apply</h3>
<pre><code>val user = User().apply {
    name = "Praveen"
    age = 30
}
</code></pre>

<h3>also</h3>
<pre><code>list.also {
    println("Logging: $it")
}
</code></pre>

<h3>with</h3>
<pre><code>with(user) {
    println(name)
    println(age)
}
</code></pre>

The with function is used when you want to call multiple methods or access multiple properties on the same object without repeating the object's name.

1. How with Works
Non-Extension: Unlike apply or let, with is a standalone function. You pass the object as an argument: with(object) { ... }.

The Receiver (this): Inside the block, the object becomes this. You can access its properties (name, age) directly.

Return Value: It returns the result of the last expression in the block (though in your example, the result is Unit because println doesn't return anything).

2. Comparison: Standard vs. with
Standard (Repetitive):

Kotlin

println(user.name)
println(user.age)
println(user.email)
Using with (Clean):

Kotlin

with(user) {
    println(name) // 'this' is implied
    println(age)
}



<h2>Scope Function Summary</h2>
<table>
<tr>
    <th>Function</th>
    <th>Null Safe</th>
    <th>Returns</th>
</tr>
<tr><td>let</td><td>✅</td><td>Lambda result</td></tr>
<tr><td>run</td><td>✅</td><td>Lambda result</td></tr>
<tr><td>apply</td><td>❌</td><td>Object</td></tr>
<tr><td>also</td><td>❌</td><td>Object</td></tr>
<tr><td>with</td><td>❌</td><td>Lambda result</td></tr>
</table>

</body>
</html>
