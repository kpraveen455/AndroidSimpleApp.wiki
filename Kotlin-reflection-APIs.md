Perfect — Kotlin reflection is a powerful feature that lets you **inspect classes, properties, functions, and annotations at runtime**. Let’s break it down clearly.

---

# Kotlin Reflection (kotlin-reflect)

## 1️⃣ What is Reflection?

> Reflection = “Introspection of code at runtime.”
> You can query **classes, functions, properties, and annotations**, and even **call functions or access properties dynamically**.

---

## 2️⃣ Import

```kotlin
import kotlin.reflect.*
import kotlin.reflect.full.*
```

> Requires dependency for JVM projects:

```gradle
implementation "org.jetbrains.kotlin:kotlin-reflect:1.8.0" 
```

---

## 3️⃣ Getting a KClass

```kotlin
val kClass: KClass<MyClass> = MyClass::class
```

* `::class` → get Kotlin class reference
* `::class.java` → get Java `Class`

---

## 4️⃣ Inspecting Properties

```kotlin
data class User(val id: Int, val name: String)

val userClass = User::class

val props = userClass.memberProperties
props.forEach {
    println("${it.name} : ${it.returnType}")
}
```

Output:

```
id : kotlin.Int
name : kotlin.String
```

---

## 5️⃣ Inspecting Functions

```kotlin
val functions = userClass.memberFunctions
functions.forEach { println(it.name) }
```

* Includes all functions, including inherited ones
* Use `declaredMemberFunctions` for only the ones **declared in the class**

---

## 6️⃣ Calling Functions Dynamically

```kotlin
val user = User(1, "Praveen")
val nameProp = User::name
println(nameProp.get(user))  // Praveen
```

```kotlin
val idProp = User::id
idProp.setter.call(user, 10) // Only if var property
```

---

## 7️⃣ Inspecting Constructors

```kotlin
val constructors = User::class.constructors
constructors.forEach { ctor ->
    println(ctor.parameters)
}
```

* You can dynamically **instantiate objects**:

```kotlin
val instance = User::class.primaryConstructor?.call(1, "Praveen")
```

---

## 8️⃣ Inspecting Annotations

```kotlin
@Deprecated("Old function")
fun oldFunc() {}

val annotations = ::oldFunc.annotations
annotations.forEach { println(it) }
```

* Works with **classes, properties, parameters, functions, and constructors**
* Combine with `kClass.findAnnotation<AnnotationType>()` for easier lookup

---

## 9️⃣ Parameter inspection

```kotlin
val params = User::class.primaryConstructor?.parameters
params?.forEach {
    println("${it.name} : ${it.type}")
}
```

* Useful for frameworks like **serialization/deserialization**

---

## 10️⃣ Common Use-Cases

* **Dependency Injection** (Dagger, Koin, Hilt)
* **Serialization/Deserialization** (Kotlinx.serialization, Gson)
* **Annotation processing** at runtime
* **Testing utilities** (mocking private methods)

---

## 11️⃣ Notes & Gotchas

* Reflection can impact **performance** → use carefully in tight loops
* Use `kotlin-reflect` dependency; basic reflection (`::class`) exists without it
* Reflection allows **accessing private members** with `isAccessible = true`
* Combine with **delegates** for dynamic property handling

---

## Interview one-liners 🎯

* `::class` → Kotlin class reference
* `KClass.memberProperties` → inspect properties
* `KClass.memberFunctions` → inspect functions
* `primaryConstructor?.call()` → create instance dynamically
* Reflection enables **runtime introspection and dynamic behavior**

---

If you want, I can now make a **complete advanced Kotlin cheat sheet** combining all these topics:

Generics → Extensions → Delegation → Coroutines → Exception Handling → Annotations → Reflection

It would be **one reference for all advanced Kotlin features**.

Do you want me to do that?
