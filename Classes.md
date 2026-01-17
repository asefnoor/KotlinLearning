# Kotlin Class Design

## Private Properties, Custom Getters/Setters, and Init Blocks

---

# 🔒 Private Properties

Use `private` to restrict access and protect internal state.

```kotlin
class BankAccount(
    val id: String,
    owner: String
) {
    private var balance: Double = 0.0

    var ownerName: String = owner
        private set

    fun deposit(amount: Double) {
        if (amount > 0) {
            balance += amount
        }
    }

    fun getBalance(): Double {
        return balance
    }
}
```

---

# ⚙️ Custom Getters

Custom getters compute values when accessed.

```kotlin
class User(val firstName: String, val lastName: String) {

    val fullName: String
        get() = "$firstName $lastName"
}
```

Usage:

```kotlin
val u = User("Asif", "Noor")
println(u.fullName)
```

---

# ⚙️ Custom Setters

Custom setters control or validate changes.

```kotlin
class Person {
    var age: Int = 0
        set(value) {
            if (value >= 0) {
                field = value
            }
        }
}
```

`field` refers to the backing storage of the property.

---

# 🔐 Private Setter (Very Common)

```kotlin
class Order {
    var status: String = "CREATED"
        private set

    fun ship() {
        status = "SHIPPED"
    }
}
```

---

# 🚀 Init Block

`init` runs when the object is created.

```kotlin
class User(val email: String) {

    init {
        println("User created with email: $email")
    }
}
```

---

# ✅ Init Block for Validation

```kotlin
class Product(val name: String, val price: Double) {

    init {
        require(price >= 0) { "Price cannot be negative" }
    }
}
```

---

# 🧠 Init with Private Properties

```kotlin
class Session(token: String) {

    val id: String
    private val secretToken: String

    init {
        id = "SESSION_" + token.take(4)
        secretToken = token
    }
}
```

---

# 🏗 Real-World Example

```kotlin
class UserProfile(
    val id: String,
    name: String
) {
    var name: String = name
        set(value) {
            field = value.trim()
        }

    val isValid: Boolean
        get() = name.length >= 3

    init {
        require(id.isNotEmpty()) { "Id cannot be empty" }
    }
}
```

---

# 🆚 Swift vs Kotlin Mapping

| Swift              | Kotlin              |
| ------------------ | ------------------- |
| private(set) var x | var x private set   |
| computed var       | custom `get()`      |
| didSet / willSet   | custom `set(value)` |
| init {}            | init {}             |

---

# 🎯 Practice Challenge

Create a `Student` class with:

* `id` (val, required)
* `name` (var, trims spaces in setter)
* `marks` (private var)
* `grade` (custom getter → "A/B/C/F")
* `init` block that prevents empty id
* `addMarks(points: Int)` function

---

Happy coding 🚀
This pattern is heavily used in Android apps, clean architecture, and interview questions.
