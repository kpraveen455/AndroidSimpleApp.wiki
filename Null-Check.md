<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Kotlin Null Safety Cheat Sheet</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
            max-width: 900px;
            margin: auto;
            padding: 20px;
            line-height: 1.6;
        }
        h1, h2, h3 {
            color: #6f42c1;
        }
        pre {
            background: #f6f8fa;
            padding: 12px;
            border-radius: 6px;
            overflow-x: auto;
        }
        code {
            color: #d63384;
        }
        table {
            border-collapse: collapse;
            width: 100%;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 8px;
        }
        th {
            background: #f0f0f0;
        }
    </style>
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
