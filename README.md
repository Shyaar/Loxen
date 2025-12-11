# **Loxen — Smart Savings + Yield Automation Platform**

Loxen is a decentralized savings platform that lets users lock their assets for a chosen duration while the locked assets automatically earn yield from an external yield farm. Loxen itself does **not** calculate or distribute rewards — the integrated yield farm handles all yield generation. Loxen focuses solely on secure locking, automated routing, and releasing funds at maturity.

---

## 🚀 **Overview**

Loxen enables users to:

* Deposit assets into a time‑locked savings position.
* Automatically route deposited funds to a yield farm.
* Accumulate yield directly from the farm while funds remain locked.
* Add additional funds to their existing lock at any time.
* Withdraw principal + farm‑generated rewards when the lock expires.

Yield generation begins **immediately after funds are deposited into the farm**, and increases proportionally when users add more deposits.

---

## 🌟 **Key Features**

### **1. Time‑Locked Savings**

Users choose a lock duration when creating a savings position. While locked:

* Funds cannot be withdrawn early.
* Yield continues to accumulate normally in the external farm.

### **2. Automatic Yield Farming**

All user deposits are immediately supplied to the configured underlying yield farm. Loxen does **not** compute APY or distribute rewards — the farm’s reward logic handles it all.

### **3. Flexible Top‑Ups**

Users can add more assets to their existing lock without extending the lock duration.

* Top‑ups increase the farmed balance.
* Additional yield begins accumulating from the moment the new funds are added.
* No backdating of rewards.

### **4. Farm‑Native Yield Tracking**

Rewards stay inside the yield farm until lock expiration.
Loxen only withdraws:

* Original principal
* All accumulated farm rewards

### **5. Automated Withdrawals at Maturity**

Once the lock period ends:

* Loxen withdraws funds from the farm.
* User receives their principal + yield into their wallet.

---

## 🧩 **How It Works**

### **1. Deposit**

User chooses lock duration → Loxen records lock → funds are sent directly to the yield farm.

### **2. Yield Accumulation**

The yield farm begins generating rewards immediately.

### **3. Top‑Up (Optional)**

User may add more funds anytime.

* Balance in the farm increases.
* Yield increases from this moment forward.

### **4. Unlock**

At the end of the lock duration, the position becomes withdrawable.

### **5. Withdraw**

Loxen withdraws from the farm and sends everything to the user.

---

## 🔐 **Security Model**

* No reward calculations or APY manipulation risks, since Loxen does not issue rewards.
* All rewards originate from the external farm.
* Smart contracts ensure funds remain locked until maturity.
* Only the user can withdraw after expiration.
* Admin cannot move or access user funds.

---

## 🛠 **Smart Contract Architecture**

### **Contracts**

* `LoxenVault.sol` — core deposits, locking, top‑ups, withdrawals.
* `FarmAdapter.sol` — interface for interacting with different yield farms.
* `LockManager.sol` — manages lock duration and validation.

### **State Per User**

* `totalDeposited` — total amount deposited (including top‑ups).
* `lockEnd` — timestamp when user can withdraw.
* `farmShares` — representation of the user’s position inside the farm (if applicable).

---

## 🧮 **Yield Generation Details**

* Yield comes entirely from the integrated farm.
* The farm dictates reward rate (e.g., per block / per second).
* Top‑ups increase the user's farmed amount, increasing future rewards.
* Yield is not retroactive.
* Loxen does not modify or simulate APY.

---

## 📘 **Example User Flow**

### **User deposits 100 USDC:**

* Funds locked for 30 days.
* Sent to farm.
* Farm begins generating yield.

### **After 10 days, user deposits another 100 USDC:**

* New funds join the farm immediately.
* Yield doubles from that moment.
* No change to lock duration.
* No backdated rewards.

### **Day 30 (lock expiration):**

* Loxen withdraws full farm balance.
* User receives principal + all farm rewards.

---

## 📄 **License**

MIT License.

---

## 📫 **Support & Contact**

For support, integrations, or partnership inquiries, contact the Loxen team.

---

**Loxen — Save Smart. Earn Effortlessly.**
