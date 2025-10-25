
# FundFlow - Decentralized Donation & Beneficiary Management Smart Contract (Clarity)

## 📜 Overview

This smart contract implements a **decentralized donation and fund utilization management system** on the Stacks blockchain using **Clarity**. It allows administrators and moderators to manage beneficiaries, track donations, and approve fund utilization transparently.

It supports:

* Role-based access control (Admin / Moderator / Beneficiary)
* Beneficiary registration and status tracking
* Donation recording with on-chain fund transfers
* Utilization (fund usage) tracking and approval
* Querying donations and utilization logs

---

## 🚀 Features

* **Role Management:** Assign or remove user roles (Admin, Moderator, Beneficiary)
* **Beneficiary Registration:** Moderators can register new beneficiaries with goals and descriptions
* **Donations:** Users can donate STX to beneficiaries
* **Utilization Tracking:** Admins can log and approve how funds are used
* **Transparency:** All donations and utilization entries are stored on-chain and queryable

---

## 🧩 Roles

| Role            | Constant                | Description                       | Permissions                                           |
| --------------- | ----------------------- | --------------------------------- | ----------------------------------------------------- |
| **Admin**       | `ROLE-ADMIN (u1)`       | Contract owner or delegated admin | Full access, can manage roles and approve utilization |
| **Moderator**   | `ROLE-MODERATOR (u2)`   | Trusted user appointed by admin   | Can register beneficiaries                            |
| **Beneficiary** | `ROLE-BENEFICIARY (u3)` | Fund recipient                    | Can receive donations and have utilization tracked    |

---

## ⚙️ Data Structures

### 🗂 Maps

| Map             | Description                       | Keys                  | Values                                                          |
| --------------- | --------------------------------- | --------------------- | --------------------------------------------------------------- |
| `roles`         | Stores user roles                 | `{ user: principal }` | `{ role: uint }`                                                |
| `beneficiaries` | List of registered beneficiaries  | `{ id: uint }`        | `{ name, description, target-amount, received-amount, status }` |
| `donations`     | Records all donations             | `{ id: uint }`        | `{ donor, beneficiary-id, amount, timestamp }`                  |
| `utilization`   | Tracks fund usage per beneficiary | `{ id: uint }`        | `{ beneficiary-id, milestone, description, amount, status }`    |

### 🔢 Variables

| Variable            | Type        | Purpose                                       |
| ------------------- | ----------- | --------------------------------------------- |
| `contract-owner`    | `principal` | Stores the contract deployer’s address        |
| `beneficiary-count` | `uint`      | Tracks the number of registered beneficiaries |
| `donation-count`    | `uint`      | Tracks total number of donations              |
| `utilization-count` | `uint`      | Tracks total utilization entries              |

---

## 🔐 Role Management Functions

### `set-role (user principal) (new-role uint)`

Assigns a new role to a user.
**Access:** Admin only
**Returns:** `(ok true)` or `ERR-NOT-AUTHORIZED`

---

### `remove-role (user principal)`

Removes a user’s role.
**Access:** Admin only
**Returns:** `(ok true)` or `ERR-NOT-AUTHORIZED`

---

## 💠 Beneficiary Management

### `register-beneficiary (name (string-utf8 50)) (description (string-utf8 255)) (target-amount uint)`

Registers a new beneficiary.
**Access:** Moderator or higher
**Returns:** `(ok beneficiary-id)` or `ERR-INVALID-INPUT`

---

### `get-beneficiary (id uint)`

Fetch details of a specific beneficiary.
**Access:** Read-only
**Returns:** `(ok beneficiary-data)` or `ERR-BENEFICIARY-NOT-FOUND`

---

## 💰 Donations

### `donate (beneficiary-id uint) (amount uint)`

Transfers STX from the donor to the contract for a specific beneficiary.
Records the donation on-chain.
**Access:** Public
**Returns:** `(ok true)` or appropriate error (e.g., `ERR-INSUFFICIENT-FUNDS`)

---

### `get-donation-by-id (donation-id uint)`

Fetch a single donation record.
**Access:** Read-only
**Returns:** `(ok donation)` or `ERR-NOT-FOUND`

---

### `get-donation-count`

Returns the total number of donations recorded.
**Access:** Read-only
**Returns:** `(ok uint)`

---

## 🧾 Fund Utilization

### `add-utilization (beneficiary-id uint) (description (string-utf8 255)) (amount uint)`

Logs a new utilization record for how funds are used.
**Access:** Admin only
**Returns:** `(ok milestone)` or `ERR-INVALID-INPUT`

---

### `approve-utilization (beneficiary-id uint) (milestone uint)`

Approves a pending utilization milestone for a beneficiary.
**Access:** Admin only
**Returns:** `(ok true)` or error (e.g., `ERR-INSUFFICIENT-FUNDS`)

---

### `get-utilization-by-id (utilization-id uint)`

Fetch a utilization record.
**Access:** Read-only
**Returns:** `(ok utilization)` or `ERR-NOT-FOUND`

---

### `get-utilization-count`

Returns the total number of utilization records.
**Access:** Read-only
**Returns:** `(ok uint)`

---

## ⚠️ Error Codes

| Code   | Constant                    | Description                  |
| ------ | --------------------------- | ---------------------------- |
| `u100` | `ERR-NOT-AUTHORIZED`        | Caller not authorized        |
| `u101` | `ERR-ALREADY-REGISTERED`    | Entity already exists        |
| `u102` | `ERR-NOT-FOUND`             | Requested record not found   |
| `u103` | `ERR-INSUFFICIENT-FUNDS`    | Not enough balance or funds  |
| `u104` | `ERR-BENEFICIARY-NOT-FOUND` | Beneficiary not found        |
| `u105` | `ERR-UTILIZATION-NOT-FOUND` | Utilization record not found |
| `u106` | `ERR-INVALID-INPUT`         | Invalid function input       |

---

## 🧩 Contract Initialization

When the contract is deployed:

* The **deployer** becomes both the `contract-owner` and an **Admin**
* `initialize-contract` automatically runs to set these values

---

## 🧠 Example Usage Flow

1. **Admin** deploys contract → automatically becomes Admin
2. **Admin** assigns a Moderator:

   ```clarity
   (contract-call? .donation-contract set-role 'SP123... u2)
   ```
3. **Moderator** registers a new Beneficiary:

   ```clarity
   (contract-call? .donation-contract register-beneficiary "Charity A" "Water project" u10000)
   ```
4. **User** donates to the beneficiary:

   ```clarity
   (contract-call? .donation-contract donate u1 u500)
   ```
5. **Admin** logs and approves fund utilization:

   ```clarity
   (contract-call? .donation-contract add-utilization u1 "Used for well construction" u500)
   (contract-call? .donation-contract approve-utilization u1 u1)
   ```

---

## 🧾 License

MIT License — open for educational and community use.

