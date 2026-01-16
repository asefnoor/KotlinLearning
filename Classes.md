
Private properties

class BankAccount(
    val id: String,
    owner: String
) {
    private var balance: Double = 0.0   // only accessible inside this class

    var ownerName: String = owner
        private set    // readable from outside, changeable only inside

    fun deposit(amount: Double) {
        if (amount > 0) {
            balance += amount
        }
    }

    fun getBalance(): Double {
        return balance
    }
}

val acc = BankAccount("ACC1001", "Asif")

// acc.balance ❌ not accessible
// acc.ownerName = "Ali" ❌ not allowed

acc.deposit(500.0)
println(acc.getBalance()) // 500.0

