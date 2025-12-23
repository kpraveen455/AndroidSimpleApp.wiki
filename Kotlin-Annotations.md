<html><head></head><body><p>Perfect! Kotlin annotations are similar to Java’s, but Kotlin adds a few <strong>Kotlin-specific enhancements</strong>. Let’s go step by step.</p><hr><h1>Kotlin Annotations</h1><hr><h2>1️⃣ What are annotations?</h2><blockquote><p>Metadata you can attach to <strong>classes, functions, properties, parameters, expressions</strong>, etc., to <strong>provide additional information</strong> to the compiler or runtime tools.</p></blockquote><p>Examples: <code inline="">@Deprecated</code>, <code inline="">@JvmStatic</code>, <code inline="">@Inject</code>.</p><hr><h2>2️⃣ Creating Annotations</h2><h3>Basic syntax</h3><pre><code class="language-kotlin">@Target(AnnotationTarget.CLASS, AnnotationTarget.FUNCTION)
@Retention(AnnotationRetention.RUNTIME)
annotation class Fancy(val author: String, val version: Int = 1)
</code></pre><h3>Explanation</h3>
Keyword | Meaning
-- | --
@Target | Where the annotation can be used (CLASS, FUNCTION, PROPERTY, etc.)
@Retention | When the annotation is stored (SOURCE, BINARY, RUNTIME)
val author | Parameter for the annotation
val version = 1 | Default value

<hr><h2>7️⃣ Repeatable annotations</h2><pre><code class="language-kotlin">@Repeatable
annotation class Tag(val name: String)

@Tag("UI")
@Tag("Important")
class MyView
</code></pre><hr><h2>8️⃣ Key points</h2><ul><li><p>Annotations <strong>cannot contain logic</strong>, only data (parameters).</p></li><li><p>Use <code inline="">Retention.RUNTIME</code> if you need <strong>reflection</strong>.</p></li><li><p>Kotlin can use <strong>Java annotations seamlessly</strong>.</p></li><li><p>Annotations are widely used in frameworks (Android, Spring, Dagger/Hilt).</p></li></ul><hr><p>✅ Interview one-liners</p><ul><li><p>Kotlin annotations = metadata attached to code</p></li><li><p>Use <code inline="">@Target</code> to restrict usage</p></li><li><p>Use <code inline="">@Retention</code> to control lifetime</p></li><li><p><code inline="">@Repeatable</code> allows multiple annotations</p></li><li><p>Can access via <strong>reflection</strong></p></li></ul><hr><p>If you want, I can next create a <strong>complete Kotlin Advanced Features Cheat Sheet</strong>, combining:</p><p>Generics → Extensions → Delegation → Coroutines → Exception Handling → Annotations</p><p>This would be a single <strong>ready reference</strong> for everything advanced in Kotlin.</p><p>Do you want me to do that?</p></body></html>