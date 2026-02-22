To build a senior-level banking system, we need a **Project Definition Document** that serves as our "North Star." This ensures we aren't just writing code, but building a resilient financial ecosystem.

## Project Title: **ApexCore Banking API**

**Concept:** A high-concurrency, asynchronous Neo-Bank backend designed for high-integrity financial transactions, UPI-style peer-to-peer (P2P) transfers, and automated auditing.

---

## 1. Core Objectives

* **Absolute Financial Integrity:** Every balance change must be backed by an immutable ledger entry.
* **High Concurrency:** Support multiple simultaneous transactions without data corruption using row-level locking.
* **Transactional Atomicity:** Ensure that "Transfer" operations (Debit A + Credit B) either succeed completely or fail completely (ACID compliance).
* **Scalability:** Separate business logic (Services) from API routes to allow the system to grow.

---

## 2. Functional Requirements (The "What")

### A. User & Identity Management

* **Multi-Account Ownership:** A single user can hold multiple account types (Savings, Current, Salarized).
* **Secure Authentication:** JWT-based login with hashed transaction PINs for transfer authorization.
* **UPI Integration:** Virtual Payment Address (VPA) generation (e.g., `user@apexbank`).

### B. Banking Operations

* **Polymorphic Accounts:** Different rules for different accounts (e.g., 8% interest for Savings, 10k minimum for Current).
* **P2P Transfer Engine:** Instant internal transfers via UPI ID or Account Number.
* **Automated Interest:** A background service to periodically apply interest to all applicable accounts.

### C. Advanced Logic (Senior Level)

* **Idempotency:** A safety mechanism to prevent duplicate charges if a user clicks "Pay" twice.
* **Audit Trail (Ledger):** A "Source of Truth" table that logs timestamp, transaction type, unique ID, and "balance after" for every move.

---

## 3. Technical Stack (The "How")

* **Framework:** FastAPI (Asynchronous) for high-performance I/O.
* **Database:** PostgreSQL (The industry standard for relational financial data).
* **ORM:** SQLAlchemy 2.0 (Async) with Alembic for database migrations.
* **Task Queue:** Redis + BackgroundTasks for non-blocking operations like email receipts or monthly audits.

---

## 4. Database Relationship Strategy

We will implement a relational schema that handles the complexity of a real bank:

1. **Users Table:** Stores profile and credentials.
2. **Accounts Table:** Uses "Joined Table Inheritance" to handle Savings, Current, and Salarized accounts in one queryable structure.
3. **Transactions (Ledger) Table:** An append-only table. **No updates or deletes allowed.**.
4. **Branches Table:** Links accounts to a physical/logical banking hub and a manager.

---

## 5. Success Metrics

* **Audit Pass:** The sum of all Ledger entries must always equal the current account balance.
* **Race Condition Test:** The system must correctly handle 100 simultaneous withdrawal requests that exceed the balance, allowing only the valid ones through.

**Does this project definition capture the "Senior Complexity" you are looking for? If so, I can provide the `requirements.txt` and the first file: `app/db/models.py` to define the database schema.**
