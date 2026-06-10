<div align="center">

<h1>🔗 UPI Offline Mesh</h1>

<p><strong>Offline UPI payments routed through a Bluetooth-style mesh network — no internet required between sender and settlement.</strong></p>

<p>
  <img src="https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17+"/>
  <img src="https://img.shields.io/badge/Spring_Boot-3.3.5-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/H2-In--Memory_DB-0b6fa4?style=for-the-badge&logo=h2&logoColor=white" alt="H2 DB"/>
  <img src="https://img.shields.io/badge/Maven-Wrapper-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white" alt="Maven"/>
  <img src="https://img.shields.io/badge/Crypto-RSA--OAEP_+_AES--256--GCM-8A2BE2?style=for-the-badge&logo=gnuprivacyguard&logoColor=white" alt="Crypto"/>
  <img src="https://img.shields.io/badge/license-Demo%2FLearning-lightgrey?style=for-the-badge" alt="License"/>
</p>

<p>
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-demo-flow">Demo Flow</a> •
  <a href="#-api-reference">API Reference</a> •
  <a href="#-how-the-hard-problems-are-solved">Security Design</a> •
  <a href="#-tests">Tests</a>
</p>

---

> **You're in a basement. Zero connectivity. You send your friend ₹500.**  
> Your phone encrypts the payment, broadcasts it to nearby phones, and the packet hops device-to-device until *some* phone walks outside, gets 4G, and silently uploads it to the backend.  
> The backend decrypts, deduplicates, and settles — **exactly once, tamper-proof.**

</div>

---

## 📋 Table of Contents

1. [What this Project Proves](#-what-this-project-proves)
2. [Tech Stack](#-tech-stack)
3. [Project Structure](#-project-structure)
4. [Quick Start](#-quick-start)
5. [Architecture](#-architecture)
6. [Demo Flow (Step-by-Step)](#-demo-flow-step-by-step)
7. [How the Hard Problems Are Solved](#-how-the-hard-problems-are-solved)
8. [API Reference](#-api-reference)
9. [File-by-File Walkthrough](#-file-by-file-walkthrough)
10. [Tests](#-tests)
11. [Production vs. Demo Comparison](#-production-vs-demo-comparison)
12. [Known Limitations](#-known-limitations-of-the-concept)
13. [Troubleshooting](#-troubleshooting)
14. [License](#-license)

---

## ✅ What this Project Proves

Three things working **end-to-end**:

| # | Guarantee | Mechanism |
|---|-----------|-----------|
| 1 | **Confidentiality & Integrity** — intermediaries cannot read or tamper with the payment | Hybrid RSA-OAEP + AES-256-GCM encryption |
| 2 | **Exactly-once settlement** — even if 100 bridges deliver the same packet simultaneously, the sender is debited only once | Atomic `putIfAbsent` on SHA-256 ciphertext hash (idempotency cache) |
| 3 | **Tamper / replay rejection** — a modified or replayed ciphertext is caught before it touches the ledger | GCM authentication tag + `signedAt` freshness window + per-packet nonce |

You can observe all three live in the interactive dashboard at `http://localhost:8080`.

---

## 🛠 Tech Stack

| Layer | Technology | Why |
|-------|------------|-----|
| **Language** | Java 17 | LTS, modern records & sealed classes |
| **Framework** | Spring Boot 3.3.5 | Auto-config, embedded Tomcat, JPA |
| **Persistence** | H2 In-Memory | Zero setup for demo; swap to PostgreSQL in prod |
| **Templating** | Thymeleaf | Server-side dashboard HTML |
| **Cryptography** | JDK `javax.crypto` | RSA-OAEP + AES-256-GCM, no external deps |
| **Build** | Maven Wrapper (`mvnw`) | No Maven install required |
| **Testing** | JUnit 5 + Spring Test | Concurrency & integration tests |

---

## 📁 Project Structure

```
upi-offline-mesh/
│
├── pom.xml                          # Maven build — Spring Boot 3.3.5, Java 17
├── mvnw / mvnw.cmd                  # Maven wrapper (no install needed)
├── README.md                        # This file
│
└── src/
    ├── main/
    │   ├── resources/
    │   │   ├── application.properties       # H2 DB, port 8080, TTL config
    │   │   └── templates/
    │   │       └── dashboard.html           # Interactive demo UI (Thymeleaf)
    │   │
    │   └── java/com/demo/upimesh/
    │       ├── UpiMeshApplication.java      # Spring Boot entry point
    │       │
    │       ├── model/                       # ── Domain Layer ──
    │       │   ├── Account.java             # JPA entity; @Version = optimistic locking
    │       │   ├── AccountRepository.java   # Spring Data JPA
    │       │   ├── Transaction.java         # Settled-tx ledger; unique index on packetHash
    │       │   ├── TransactionRepository.java
    │       │   ├── MeshPacket.java          # Wire format — outer fields readable, ciphertext opaque
    │       │   └── PaymentInstruction.java  # Decrypted payload (sender/receiver/amount/nonce/time)
    │       │
    │       ├── crypto/                      # ── Cryptography Layer ──
    │       │   ├── ServerKeyHolder.java     # Generates RSA-2048 keypair on startup
    │       │   └── HybridCryptoService.java # RSA-OAEP + AES-256-GCM encrypt/decrypt + hash
    │       │
    │       ├── service/                     # ── Business Logic ──
    │       │   ├── DemoService.java         # Seeds accounts; simulates sender phone
    │       │   ├── VirtualDevice.java       # One simulated phone in the mesh
    │       │   ├── MeshSimulatorService.java# Gossip protocol across virtual devices
    │       │   ├── IdempotencyService.java  # ConcurrentHashMap ≈ Redis SETNX
    │       │   ├── SettlementService.java   # @Transactional debit + credit + ledger insert
    │       │   └── BridgeIngestionService.java # THE pipeline: hash→claim→decrypt→verify→settle
    │       │
    │       ├── controller/                  # ── HTTP Layer ──
    │       │   ├── ApiController.java       # All REST endpoints
    │       │   └── DashboardController.java # Serves dashboard at /
    │       │
    │       └── config/
    │           └── AppConfig.java           # @EnableScheduling for cache eviction
    │
    └── test/java/com/demo/upimesh/
        └── IdempotencyConcurrencyTest.java  # 3-bridges-at-once + tamper test
```

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Version | Check |
|---|---|---|
| JDK | 17 or newer | `java -version` |
| Internet (first run only) | — | Downloads ~90 MB of deps |

> **That's it.** No database, no Redis, no Docker, no Maven install. The wrapper handles everything.

---

### ▶ Run on Windows

```cmd
.\mvnw.cmd spring-boot:run
```

### ▶ Run on macOS / Linux

```bash
./mvnw spring-boot:run
```

> **First run:** Downloads Maven (~10 MB) + dependencies (~80 MB). Allow 2–3 minutes.  
> **Subsequent runs:** Start in ~5 seconds.

---

### 🌐 Open the Dashboard

Once you see:
```
Started UpiMeshApplication in X.XXX seconds
```

Open your browser at:

**➡ http://localhost:8080**

You'll see a live dashboard with account balances, mesh state, and controls.

---

### 🧪 Run the Tests

```cmd
.\mvnw.cmd test
```

Run a specific test:
```cmd
.\mvnw.cmd test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
```

### 🛑 Stop the Server

`Ctrl+C` in the terminal.

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          SENDER PHONE  (offline)                            │
│                                                                             │
│  PaymentInstruction {                                                       │
│    sender, receiver, amount, pinHash, nonce (UUID), signedAt (epoch ms)    │
│  }                                                                          │
│         │                                                                   │
│         ▼  Hybrid Encrypt (server's RSA public key)                         │
│                                                                             │
│  MeshPacket {                                                               │
│    packetId (UUID), ttl (5), createdAt, ciphertext (opaque blob)           │
│  }                                                                          │
└────────────────────────────────────┬────────────────────────────────────────┘
                                     │ Bluetooth Gossip (hop-by-hop)
                                     ▼
           ┌──────────┐  hop  ┌──────────┐  hop  ┌──────────┐
           │stranger-1│──────▶│stranger-2│──────▶│  bridge  │◀── walks outside,
           └──────────┘       └──────────┘       └────┬─────┘    gets 4G
                                                       │
                                                       │ HTTPS POST
                                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SPRING BOOT BACKEND  (this project)                      │
│                                                                             │
│  POST /api/bridge/ingest                                                    │
│       │                                                                     │
│       ▼                                                                     │
│  [1] SHA-256(ciphertext) → packetHash                                       │
│       │                                                                     │
│       ▼                                                                     │
│  [2] IdempotencyService.claim(packetHash)                                   │
│       │  ConcurrentHashMap.putIfAbsent (atomic)                             │
│       │  Duplicate? → return DUPLICATE_DROPPED immediately                  │
│       ▼                                                                     │
│  [3] HybridCryptoService.decrypt(ciphertext)                                │
│       │  RSA-OAEP unwraps AES-256 key                                       │
│       │  AES-GCM decrypts payload AND verifies auth tag                     │
│       │  Tampered byte? → AEADBadTagException → INVALID                     │
│       ▼                                                                     │
│  [4] Freshness check: signedAt within last 24 hours                         │
│       │  Replayed old packet? → INVALID                                     │
│       ▼                                                                     │
│  [5] SettlementService.settle()  [@Transactional]                           │
│       ├── debit sender account   (@Version optimistic lock)                 │
│       ├── credit receiver account                                           │
│       └── insert Transaction ledger row (UNIQUE on packetHash — DB safety) │
│                                                                             │
│  Response: { outcome: "SETTLED", transactionId: 42, packetHash: "a3f8..." }│
└─────────────────────────────────────────────────────────────────────────────┘
```

### Data Flow Summary

```
Phone (offline) ──encrypt──▶ MeshPacket ──gossip──▶ Bridge ──POST──▶ Backend
                                                                         │
                                                               hash → dedupe → decrypt
                                                               verify → settle → ledger
```

---

## 🎬 Demo Flow (Step-by-Step)

The dashboard has **4 action buttons** that walk through the complete pipeline. Run them in order:

---

### Step 1 — 📤 Inject into Mesh

**Choose** sender, receiver, amount, and PIN. Click **"📤 Inject into Mesh"**.

<details>
<summary>What happens on the backend</summary>

1. `DemoService` acts as the sender's phone.
2. A `PaymentInstruction` is built with a fresh UUID nonce and the current timestamp.
3. `HybridCryptoService` encrypts it using the server's RSA-2048 public key (hybrid scheme — see [Security Design](#-how-the-hard-problems-are-solved)).
4. The ciphertext is wrapped in a `MeshPacket` with `ttl=5`.
5. The packet is handed to `phone-alice` (an offline `VirtualDevice`).

</details>

**Expected result:** `phone-alice` shows `1 packet`.

---

### Step 2 — 🔄 Run Gossip Round

Click **"🔄 Run Gossip Round"** once or twice.

<details>
<summary>What happens on the backend</summary>

Each round, every device broadcasts its packet buffer to every other device within simulated Bluetooth range. TTL decrements per hop.

- After Round 1: all devices hold the packet.
- After Round 2: still all devices — TTL is just lower (simulating range limit).

In reality, this happens organically as phones pass each other.

</details>

**Expected result:** All 5 virtual devices show the packet.

---

### Step 3 — 📡 Bridges Upload to Backend

Click **"📡 Bridges Upload to Backend"**.

<details>
<summary>What happens on the backend</summary>

`phone-bridge` (the only device with `hasInternet=true`) simulates walking outside and getting 4G. It POSTs every packet to `/api/bridge/ingest`.

The full ingestion pipeline runs (hash → deduplicate → decrypt → freshness → settle).

</details>

**Expected result:**
- ✅ Account balances update
- ✅ A new row appears in the Transaction Ledger
- ✅ Outcome is `SETTLED`

---

### Step 4 — ⚡ Demonstrate Idempotency (The Killer Feature)

To exercise the **concurrent duplicate** case, run the concurrency test:

```cmd
.\mvnw.cmd test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
```

This fires **3 threads** delivering the same packet simultaneously, then asserts:
- Exactly **1** `SETTLED`
- Exactly **2** `DUPLICATE_DROPPED`
- Sender debited **exactly once** — not ₹1,500, but ₹500

---

## 🔐 How the Hard Problems Are Solved

### Problem 1: Untrusted Intermediaries

> *A random stranger's phone is carrying your transaction. How do you stop them from reading the amount or changing it?*

**Solution: Hybrid Encryption (RSA-OAEP + AES-256-GCM)**

Pure RSA cannot encrypt arbitrary-length data (max ~245 bytes for RSA-2048). So we use the standard hybrid pattern — the same scheme as TLS:

```
Step 1: Generate fresh AES-256 key  (per-packet, ephemeral)
Step 2: Encrypt JSON payload with AES-256-GCM  (fast + authenticated)
Step 3: Encrypt the AES key with RSA-OAEP      (only server can unwrap)
Step 4: Concatenate:
        [ 256 bytes: RSA-encrypted AES key ]
        [  12 bytes: AES-GCM IV            ]
        [   N bytes: AES ciphertext        ]
        [  16 bytes: GCM authentication tag]
```

**Why AES-GCM specifically?**  
GCM is *authenticated* encryption. If an intermediary flips **any bit** in the ciphertext, decryption throws `AEADBadTagException` — the GCM tag won't verify. The server cannot be tricked into processing tampered data.

📄 See: `HybridCryptoService.java`

---

### Problem 2: The Duplicate Storm

> *Three bridge nodes hold the same packet. They all walk outside at the same instant. All three POST simultaneously. Without deduplication, the sender is debited ₹1,500 instead of ₹500.*

**Solution: Atomic compare-and-set on the ciphertext hash**

```java
// IdempotencyService.java
Instant prev = seen.putIfAbsent(packetHash, Instant.now());
return prev == null;   // true = first claimer → proceed
                       // false = duplicate    → short-circuit
```

`ConcurrentHashMap.putIfAbsent` is **atomic**. Even if 100 threads call it at the exact same nanosecond, exactly **one** returns `null` (the first claimer). Only that thread proceeds to decrypt and settle.

**Why hash the ciphertext (not the packetId or plaintext)?**

| Option | Why it fails |
|--------|-------------|
| `packetId` | Can be rewritten by a malicious intermediary |
| Cleartext | Requires decryption first — we want to dedupe *before* spending CPU on RSA |
| **Ciphertext hash** ✅ | Byte-identical for legitimate duplicates; tampered copies have different hashes and get caught on decrypt |

**Defense in depth:** `transactions.packet_hash` has a **unique database index**. If the in-memory cache ever fails and two settlements try to write the same hash, the DB rejects the second one.

In production, `ConcurrentHashMap` → **Redis `SET key NX EX 86400`** — same semantics, distributed.

📄 See: `IdempotencyService.java`, `BridgeIngestionService.java`

---

### Problem 3: Replay Attacks

> *An attacker captured a valid ciphertext months ago. They replay it today.*

**Solution: Two independent layers**

| Layer | Mechanism | What it stops |
|-------|-----------|---------------|
| **Freshness window** | `signedAt` (epoch ms) inside encrypted payload; server rejects packets older than 24 hours | Replays of old packets |
| **Per-packet nonce** | UUID inside encrypted payload | Allows two _legitimate_ `₹100` payments from Alice to Bob (different nonces → different ciphertexts → different hashes → both settle); blocks a _replay_ of one specific packet (byte-identical ciphertext → caught by idempotency cache) |

Neither `signedAt` nor the nonce can be forged without breaking the GCM authentication tag.

📄 See: `BridgeIngestionService.java`

---

## 📡 API Reference

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Dashboard HTML |
| `GET` | `/api/server-key` | Server's RSA-2048 public key (Base64) |
| `GET` | `/api/accounts` | All accounts with current balances |
| `GET` | `/api/transactions` | Last 20 settled transactions |
| `GET` | `/api/mesh/state` | State of every virtual device in the mesh |
| `POST` | `/api/demo/send` | Simulate sender phone — encrypt & inject packet |
| `POST` | `/api/mesh/gossip` | Run one gossip round across all virtual devices |
| `POST` | `/api/mesh/flush` | Bridge devices upload their packets to the backend |
| `POST` | `/api/mesh/reset` | Clear mesh state + idempotency cache |
| `POST` | `/api/bridge/ingest` | **Production endpoint** — real bridge phones POST here |
| `GET` | `/h2-console` | Browse the in-memory H2 database |

---

### `POST /api/bridge/ingest`

This is the **core production-facing endpoint** — what a real bridge node would call.

**Request Headers:**

| Header | Required | Description |
|--------|----------|-------------|
| `Content-Type` | ✅ | `application/json` |
| `X-Bridge-Node-Id` | Optional | Identifier of the bridge node (for logging) |
| `X-Hop-Count` | Optional | Number of hops the packet has traversed |

**Request Body:**

```http
POST /api/bridge/ingest
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42
X-Hop-Count: 3

{
  "packetId":  "550e8400-e29b-41d4-a716-446655440000",
  "ttl":       2,
  "createdAt": 1730000000000,
  "ciphertext":"<Base64-encoded RSA+AES hybrid blob>"
}
```

**Response:**

```json
{
  "outcome":       "SETTLED",
  "packetHash":    "a3f8c9d1e4b2...",
  "reason":        null,
  "transactionId": 42
}
```

**Outcome values:**

| Outcome | Meaning |
|---------|---------|
| `SETTLED` | First delivery — payment processed, ledger updated |
| `DUPLICATE_DROPPED` | Idempotency cache already claimed this packet hash |
| `INVALID` | Tampered ciphertext, expired `signedAt`, or malformed packet |

---

### `POST /api/demo/send`

Simulates the sender's phone — encrypts a payment and injects it into the mesh.

**Request Body:**

```json
{
  "senderVpa":   "alice@upi",
  "receiverVpa": "bob@upi",
  "amount":      500.00,
  "pin":         "1234"
}
```

---

### `GET /api/accounts`

Returns all seeded accounts and their current balances.

**Response:**

```json
[
  { "id": 1, "vpa": "alice@upi", "balance": 4500.00 },
  { "id": 2, "vpa": "bob@upi",   "balance": 1500.00 }
]
```

---

### `GET /api/mesh/state`

Returns the state of every virtual device in the simulated mesh.

**Response:**

```json
[
  {
    "deviceId":   "phone-alice",
    "hasInternet": false,
    "packetCount": 1
  },
  {
    "deviceId":   "phone-bridge",
    "hasInternet": true,
    "packetCount": 1
  }
]
```

---

### H2 Database Console

> JDBC URL: `jdbc:h2:mem:upimesh` · Username: `sa` · Password: *(empty)*

Open: **http://localhost:8080/h2-console**

Tables:
- `ACCOUNT` — accounts and balances
- `TRANSACTION` — settled transaction ledger

---

## 📂 File-by-File Walkthrough

### Domain Layer (`model/`)

| File | Purpose |
|------|---------|
| `Account.java` | JPA entity representing a UPI account. `@Version` enables optimistic locking — if two settlements try to modify the same account simultaneously, one gets a `OptimisticLockException` and retries. |
| `AccountRepository.java` | Spring Data JPA repository; provides `findByVpa()` used during settlement. |
| `Transaction.java` | Immutable ledger entry created on settlement. Has a `UNIQUE` constraint on `packetHash` — the database-level safety net against double settlement. |
| `TransactionRepository.java` | Spring Data JPA repository; queries recent transactions for the dashboard. |
| `MeshPacket.java` | The wire format travelling through the mesh. Outer fields (`packetId`, `ttl`, `createdAt`) are cleartext for routing. `ciphertext` is an opaque Base64 blob no intermediate can read. |
| `PaymentInstruction.java` | The decrypted payload — only visible to the server after RSA unwrap. Contains `senderVpa`, `receiverVpa`, `amountPaise`, `pinHash`, `nonce`, and `signedAt`. |

### Cryptography Layer (`crypto/`)

| File | Purpose |
|------|---------|
| `ServerKeyHolder.java` | Generates a fresh RSA-2048 keypair on every startup (demo shortcut — production uses HSM/KMS). Exposes the public key for `DemoService` to encrypt with. |
| `HybridCryptoService.java` | Implements the RSA-OAEP + AES-256-GCM hybrid scheme. `encrypt()` is used by `DemoService` (simulating the sender phone). `decrypt()` is called by `BridgeIngestionService`. Also provides `sha256Hex()` for packet hashing. |

### Business Logic Layer (`service/`)

| File | Purpose |
|------|---------|
| `DemoService.java` | Seeds 5 test accounts on startup. Provides `createAndInjectPacket()` which simulates the sender's phone: builds `PaymentInstruction` → encrypts → wraps in `MeshPacket` → hands to `phone-alice`. |
| `VirtualDevice.java` | A single simulated phone. Holds a packet buffer. Has an `hasInternet` flag. Implements gossip: share packets with neighbours, decrement TTL. |
| `MeshSimulatorService.java` | Owns the fleet of 5 virtual devices. `gossipRound()` runs one broadcast pass. `flushBridges()` collects packets from internet-connected devices and calls `BridgeIngestionService`. |
| `IdempotencyService.java` | A `ConcurrentHashMap<String, Instant>` acting as an in-process Redis SETNX. `claim(hash)` returns `true` exactly once per unique hash. A background scheduler evicts entries older than 25 hours. |
| `SettlementService.java` | `@Transactional` method that debits sender, credits receiver, and inserts a `Transaction` row — all in one atomic database transaction. Uses `@Version` optimistic locking for thread safety. |
| `BridgeIngestionService.java` | **The heart of the system.** Orchestrates the full ingestion pipeline: hash → claim → decrypt → freshness check → settle. Returns an `IngestionResult` with outcome, reason, and transaction ID. |

### HTTP Layer (`controller/`)

| File | Purpose |
|------|---------|
| `ApiController.java` | Maps all `/api/**` REST endpoints. Delegates to services and serializes responses as JSON. |
| `DashboardController.java` | Serves the Thymeleaf dashboard template at `/`, passing mesh state and accounts as model attributes. |

### Configuration (`config/`)

| File | Purpose |
|------|---------|
| `AppConfig.java` | Enables `@Scheduled` support so `IdempotencyService` can run its eviction task every hour. |

---

## 🧪 Tests

**Run all tests:**
```cmd
.\mvnw.cmd test
```

**Run a specific test:**
```cmd
.\mvnw.cmd test -Dtest=IdempotencyConcurrencyTest
```

---

### Test Cases

#### `encryptDecryptRoundTrip`

**What it tests:** Basic sanity — encrypt a `PaymentInstruction`, decrypt it, verify all fields match.

```
encrypt(PaymentInstruction) → ciphertext → decrypt(ciphertext) → PaymentInstruction
```

✅ Asserts: Decrypted fields equal original.

---

#### `tamperedCiphertextIsRejected`

**What it tests:** Tamper resistance. Flip one bit in the middle of the ciphertext and attempt to ingest it.

```
ciphertext[100] ^= 0xFF  →  BridgeIngestionService.ingest()  →  INVALID
```

✅ Asserts: Outcome is `INVALID`, sender balance unchanged.

---

#### `singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`

**The headline test.** Three concurrent threads deliver the same packet to `BridgeIngestionService.ingest()` simultaneously.

```
Thread 1 ─┐
Thread 2 ─┼──▶ ingest(samePacket) simultaneously
Thread 3 ─┘

Expected:
  - 1 × SETTLED
  - 2 × DUPLICATE_DROPPED
  - Sender debited exactly once (₹500, not ₹1,500)
```

✅ Asserts: Exactly 1 `SETTLED`, 2 `DUPLICATE_DROPPED`, balance delta equals exactly the payment amount.

---

## 🏭 Production vs. Demo Comparison

| Component | This Demo | Production |
|-----------|-----------|------------|
| **Database** | H2 in-memory (reset on restart) | PostgreSQL / MySQL with read replicas |
| **Idempotency store** | `ConcurrentHashMap` (JVM-local) | Redis `SET key NX EX 86400` (distributed) |
| **RSA key management** | Regenerated on every startup | Private key in HSM (AWS KMS / HashiCorp Vault); public key pinned on devices |
| **Sender-side encryption** | `DemoService.createAndInjectPacket()` (server-side, for demo) | Same cryptography running on Android (Kotlin port) |
| **Mesh transport** | Software-simulated gossip | Real BLE GATT or Wi-Fi Direct |
| **Settlement integration** | Debit/credit on local H2 tables | Integration with NPCI / bank core system |
| **Bridge authentication** | No auth on `/api/bridge/ingest` | Mutual TLS or signed bridge-node certificates |
| **User accounts** | Seeded in-memory on startup | Real KYC-verified users, real VPAs, real PIN against bank |
| **H2 console** | Exposed at `/h2-console` | **Disabled** |
| **Rate limiting** | None | Per-bridge-node rate limit; per-sender velocity check |
| **Observability** | Logs to console | Structured logs → SIEM; alerts on `INVALID` spikes |
| **The cryptography core** | ✅ Production-shaped | Same — no changes needed |
| **The idempotency logic** | ✅ Production-shaped | Same semantics, different backing store |

---

## ⚠ Known Limitations of the Concept

These are **not implementation bugs** — they're fundamental challenges of offline payment settlement:

### 1. Receiver Cannot Verify Funds Offline
When Alice hands Bob a phone showing "₹500 sent," it's an **IOU, not settled cash**. If Alice's account is empty when the packet finally reaches the backend, settlement will be `REJECTED`. Bob has no recourse.

*This is why real offline UPI (UPI Lite) uses a pre-funded, hardware-backed wallet — to cryptographically prove available funds without internet.*

### 2. Double-Spend Risk
With ₹500, Alice could send a packet to Bob in Basement A, walk to Basement B, and send another ₹500 to Carol. Whichever packet hits the backend first wins; the other gets `REJECTED`. Same root cause as #1.

### 3. Bluetooth in Real Life Is Hard
Background BLE on Android is heavily throttled since Android 8. iOS peripheral mode is locked down. Two strangers' phones reliably forming a GATT connection while apps aren't in the foreground is genuinely difficult and battery-intensive. This demo skips that problem entirely.

### 4. Privacy & Metadata
A stranger carries your encrypted transaction on their phone. They can't *read* it, but its *existence* is metadata. A real deployment needs regulatory disclosures and a seizure policy.

---

> **For a portfolio project:** Name the concept honestly as **"mesh-routed deferred settlement"** rather than "real-time offline UPI." The cryptography and idempotency engineering here is real and worth showcasing. The *offline guarantee to the receiver* is the unsolved part.

---

## 🔧 Troubleshooting

| Problem | Fix |
|---------|-----|
| `java: command not found` | Install JDK 17+. Windows: `winget install EclipseAdoptium.Temurin.17.JDK` or download from [adoptium.net](https://adoptium.net) |
| Port 8080 already in use | Change `server.port` in `src/main/resources/application.properties` |
| First `mvnw.cmd` hangs | It's downloading Maven (~10 MB) + dependencies (~80 MB). Allow 2–3 minutes. Normal. |
| `'mvnw.cmd' is not recognized` | On PowerShell, prefix with `.\`: `.\mvnw.cmd spring-boot:run` |
| Tests fail intermittently | The concurrency test is timing-sensitive. Run it 3×; consistently failing? Please open an issue with the full output. |
| H2 console shows no data | Make sure you injected a packet and flushed bridges — accounts are seeded on startup but transactions only appear after settlement. |

---

## 📄 License

This is a **demo / learning project**. No license. Use it however you want for studying, portfolio, or building upon. Attribution appreciated but not required.

---

<div align="center">

**Built with ☕ Java · 🔐 Cryptography · 🌐 Spring Boot**

*A demonstration of offline payment mesh routing with enterprise-grade idempotency and cryptographic security.*

</div>
