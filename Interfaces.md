Alright, let’s break **Kotlin Interfaces** down cleanly and practically 👇
(I’ll keep it concise but solid, with examples you can remember in interviews.)

---

## 1️⃣ Interface Declaration

An **interface** defines a contract: *what* a class should do, not *how* (mostly).

```kotlin
interface Vehicle {
    fun start()
    fun stop()
}
```

Key points:

* Uses the `interface` keyword
* Methods are **abstract by default**
* No constructors
* Cannot store state (no backing fields)

---

## 2️⃣ Implementing Interfaces

A class implements an interface using `:` (colon).

```kotlin
class Car : Vehicle {
    override fun start() {
        println("Car started")
    }

    override fun stop() {
        println("Car stopped")
    }
}
```

Notes:

* You **must override** all abstract members
* `override` keyword is mandatory
* A class can implement **multiple interfaces**

```kotlin
class SmartCar : Vehicle, AutoDrive {
    // implement both
}
```

---

## 3️⃣ Interface Properties

Interfaces **can declare properties**, but:

* They **cannot have backing fields**
* They must be `abstract` or have a **custom getter**

```kotlin
interface User {
    val name: String
    val isLoggedIn: Boolean
        get() = true
}
```

Implementing class:

```kotlin
class AppUser(override val name: String) : User
```

Important:

* `val` → read-only
* `var` → must be overridden with getter & setter

---

## 4️⃣ Default Implementations

Unlike Java (pre-8), Kotlin allows **default method implementations**.

```kotlin
interface Logger {
    fun log(message: String) {
        println("Log: $message")
    }
}
```

Class can:

* Use it as-is
* Or override it

```kotlin
class FileLogger : Logger
```

---

## ⚠️ Multiple Interface Conflict

If two interfaces provide the **same default method**, you must resolve it.

```kotlin
interface A {
    fun show() = println("A")
}

interface B {
    fun show() = println("B")
}

class C : A, B {
    override fun show() {
        super<A>.show()
        super<B>.show()
    }
}
```

---

## 🧠 Interview Nuggets

* Interfaces support **multiple inheritance**
* No state → no constructors or backing fields
* Default methods reduce boilerplate
* Preferred over abstract classes when:

  * You need multiple inheritance
  * You only define behavior, not state

---

If you want, next we can do:

* **Interface vs Abstract Class (real interview table)**
* **Interfaces in Android / Jetpack Compose use-cases**
* **SAM interfaces & Kotlin lambdas**

Just tell me 👍
