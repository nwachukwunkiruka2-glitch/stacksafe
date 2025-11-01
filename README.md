# 🏦 StackSafe



## 📖 Overview

**StackSafe** is a **smart contract** built on the **Stacks blockchain** that provides a secure vault for storing, depositing, and withdrawing **STX tokens**.

The vault implements a robust security model with:

* Comprehensive **balance tracking**
* **Emergency pause** functionality (for security incidents)
* Transparent **deposit history**
* Owner-only **administrative control**

StackSafe ensures that users can deposit and withdraw STX safely while maintaining full transparency and auditability on-chain.

---

## 🔒 Key Features

| Feature                      | Description                                                                             |
| ---------------------------- | --------------------------------------------------------------------------------------- |
| **Secure Deposits**          | Users can deposit STX tokens into the vault and track their balances.                   |
| **Withdrawals**              | Users can withdraw their deposited tokens at any time.                                  |
| **Pause/Unpause Contract**   | The contract owner can pause the contract in emergencies to prevent malicious activity. |
| **Deposit History Tracking** | Every user’s deposit is recorded with block height and timestamp.                       |
| **Total Deposits Counter**   | The contract tracks the overall STX stored in the vault.                                |
| **Owner Access Control**     | Certain administrative functions are restricted to the contract owner.                  |

---

## ⚙️ Contract Structure

| Section                 | Description                                                           |
| ----------------------- | --------------------------------------------------------------------- |
| **Constants**           | Predefined error codes, contract owner, and fixed variables.          |
| **Data Variables**      | Tracks the paused state and total deposits.                           |
| **Data Maps**           | Maintains user balances, deposit history, and per-user deposit count. |
| **Public Functions**    | Includes deposit, withdraw, pause, and unpause operations.            |
| **Read-only Functions** | Provides access to balances, deposit history, and contract status.    |

---

## 🧩 Functions Overview

### 🪙 `deposit (amount uint)`

Allows a user to deposit STX into the vault.

* Transfers STX from user to contract
* Updates user balance and total deposits
* Records the transaction in deposit history

**Errors:**

* `err-invalid-amount` – amount must be greater than zero
* `err-contract-paused` – contract is paused
* `err-transfer-failed` – STX transfer failed

---

### 💸 `withdraw (amount uint)`

Allows users to withdraw STX tokens.

* Ensures sufficient balance
* Deducts from user balance and total deposits
* Transfers STX from contract to user

**Errors:**

* `err-insufficient-balance` – insufficient funds
* `err-transfer-failed` – STX transfer failed

---

### ⏸️ `pause-contract`

Pauses all deposit and withdrawal operations.

* Only callable by **contract owner**
* Prevents further transactions during security issues

**Errors:**

* `err-owner-only` – caller is not the owner
* `err-already-paused` – contract is already paused

---

### ▶️ `unpause-contract`

Unpauses the contract after a pause event.

* Only callable by **contract owner**

**Errors:**

* `err-not-paused` – contract is not currently paused

---

### 🔍 Read-only Functions

| Function                                 | Description                                       |
| ---------------------------------------- | ------------------------------------------------- |
| `get-balance (user)`                     | Returns user’s STX balance in the vault           |
| `is-paused`                              | Returns whether the contract is currently paused  |
| `get-total-deposits`                     | Returns total STX stored in the vault             |
| `get-deposit-history (user, deposit-id)` | Returns details of a specific deposit             |
| `get-deposit-count (user)`               | Returns total number of deposits made by the user |
| `is-contract-owner (caller)`             | Checks if caller is the contract owner            |

---

## 🧠 Design Philosophy

StackSafe was designed around **security**, **transparency**, and **simplicity**:

1. **Checks-Effects-Interactions** pattern prevents re-entrancy issues.
2. **Emergency Pause Control** allows quick response to vulnerabilities.
3. **On-chain Transparency** provides clear audit trails for every deposit.

---

## 🚀 Deployment & Usage

### Prerequisites

* [Clarinet](https://docs.hiro.so/get-started/clarinet) (Stacks smart contract development tool)
* Stacks wallet for local testing
* Node.js (optional, for testing frameworks)

### Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/stacksafe.git
   cd stacksafe
   ```

2. **Compile the contract**

   ```bash
   clarinet check
   ```

3. **Deploy to testnet**

   ```bash
   clarinet deploy --network testnet
   ```

4. **Interact with the contract**

   ```bash
   clarinet console
   ```

   Example:

   ```clarity
   (contract-call? .stacksafe deposit u100000)
   (contract-call? .stacksafe withdraw u50000)
   (contract-call? .stacksafe get-balance tx-sender)
   ```

---

## 🧾 Example Usage

**Deposit Example:**

```clarity
(contract-call? .stacksafe deposit u100000)
```

**Withdraw Example:**

```clarity
(contract-call? .stacksafe withdraw u50000)
```

**Check Total Deposits:**

```clarity
(contract-call? .stacksafe get-total-deposits)
```

**Pause Contract (owner only):**

```clarity
(contract-call? .stacksafe pause-contract)
```

---

## ⚠️ Security Considerations

* All fund transfers are wrapped in `try!` to prevent loss of funds on failed transactions.
* The **contract owner** is defined as `tx-sender` at deployment.
* Contract must be **paused** before performing critical upgrades or responding to anomalies.

---

## 🤝 Contributing

Contributions are welcome!
To contribute:

1. Fork this repository
2. Create a new branch
3. Commit your changes
4. Submit a pull request

---

## 📄 License

This project is licensed under the **MIT License** — free for modification and distribution with attribution.


