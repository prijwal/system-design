---
title: System Design Topics
markmap:
  colorFreezeLevel: 2
  initialExpandLevel: 2
---

# System Design Topics

## ✍️ Writing Rules (read before every edit) <!-- markmap: fold -->
### 1. Learn my style first
- Re-read the file. My latest edits are the source of truth, not your earlier version.
- Diff it against the last version you wrote: what I added, removed, reworded, merged or moved.
- Model section: Security → Encryption → Modes of Operation (GCM = deep topic, ECB/CBC = simple topic).
- If my new edits contradict a rule below, follow my edits and tell me which rule changed.
### 2. Structure
- One node per concept, with everything about it inside. No separate summary that repeats it.
- Order: name → full form → one line on what it does → "How it works" → "Important" (only if needed).
- Simple topic: 3-5 flow lines. Deep topic: numbered bold steps (1. Initialize, 2. ..., Final Output).
- Put use cases next to the item, not in a separate "Practical Usage" node.
- Attacks: "Idea:" one line, "Fix:" one line.
### 3. Language
- Short, plain English sentences. One fact per line.
- Expand every acronym and define every term where it is first used (Nonce = Number used once).
- Say why it exists, not only what it is (Padding exists because AES has a fixed block size).
- Show flows with symbols: P1 → AES encrypt → C1. Use → ⊕ = + and backticks for formulas.
- Use concrete numbers (96-bit nonce, 128-bit tag, 4 KB sector).
- Skip trivia, repeated points and long "·" chains. Add 📜 History only to main topics, not sub-parts.
### 4. Editing
- Markmap format: nested "-" lists, 2-space indent, no ASCII diagrams or tables.
- Change only the requested topic. Never rewrite or restore anything I edited or deleted.
- If something I wrote is technically wrong, tell me; don't silently fix it.
### 5. Finish
- Reply in 3 lines max: where it is in the map, what you added, any mistakes you found.

## Fundamentals
### Back-of-Envelope Estimation
### Latency Numbers
### Availability & Nines
### Scalability (Vertical / Horizontal)
### CAP & PACELC
### Trade-offs

## Computer Systems
### Processes & Threads
### Memory & CPU Caches
### Disk & File Systems
### I/O Models (epoll, io_uring)
### Concurrency & Locks
### JVM & Garbage Collection
### Data Structures for Systems
### Probabilistic Data Structures
### Spatial Indexes

## Networking
### OSI & TCP/IP
### TCP
### UDP
### QUIC
### HTTP (1.1 / 2 / 3)
### DNS
### CDN
### Load Balancers
### Proxies & API Gateway
### Service Mesh

## Communication
### REST
### gRPC
### GraphQL
### WebSockets
### Server-Sent Events
### Long Polling
### WebRTC
### Webhooks
### Serialization (JSON / Protobuf / Avro)

## Security
### What's mostly used today
- Key exchange (TLS, SSH, Signal) → ECDHE / X25519, not RSA. TLS 1.3 removed RSA here. Hybrids with ML-KEM (post-quantum key exchange) are growing.
- Signatures in certificates → RSA still very common, ECDSA growing.
- JWT (JSON Web Token) → RS256 (RSA) very common, ES256 (ECDSA) / EdDSA newer.
- SSH keys → Ed25519 is the modern default, RSA on older setups.
- Encrypting to a public key → RSA-OAEP, ECIES. ElGamal is rare.
### Encryption ✅
- 📄 [Notes: DES → Hybrid](./cryptography-story-des-to-hybrid.pdf)
- Symmetric (one shared key)
  - Stream Ciphers (byte by byte)
    - RC4 — 1987 · keystream patterns · banned from TLS 2015
      - 📜 History: Ron Rivest designed it in 1987 at RSA Security ("Rivest Cipher 4") and kept it a trade secret. In 1994 someone anonymously leaked the code on the Cypherpunks mailing list. Its simplicity made it everywhere — WEP Wi-Fi, SSL/TLS — until WEP was broken in 2001 and RFC 7465 banned it from TLS in 2015.
    - ChaCha20 — 2008 · key + nonce + counter · fast without AES hardware · with Poly1305 in TLS 1.3
      - How it works
        - Inputs: Key (256-bit secret) + Nonce (96-bit, unique per message) + Counter (32-bit block counter)
        - 1. Generate keystream
          - Key + Nonce + Counter → ChaCha20 (20 rounds of add, rotate, XOR) → 64-byte keystream block
          - Counter increases by 1 for each block → a different keystream block each time.
        - 2. Encrypt
          - Plaintext ⊕ Keystream → Ciphertext
          - No padding, because it is a stream cipher.
        - 3. Decrypt
          - Same Key + Nonce + Counter → same keystream
          - Ciphertext ⊕ Keystream → Plaintext
      - Important
        - Never use the same nonce twice with the same key. Same key + nonce → same keystream → `C1 ⊕ C2 = P1 ⊕ P2`, which leaks how the two messages relate.
        - Nonce changes per message. Counter changes per block inside that message.
        - 32-bit counter → maximum 256 GiB per message.
  - Block Ciphers (fixed-size blocks)
    - DES — 1977 · 64-bit block · 56-bit key · 16-round Feistel
      - 📜 History: In 1973 the US National Bureau of Standards (now NIST) asked for a public cipher for banks and ATMs. IBM submitted Lucifer, designed by Horst Feistel. The NSA cut the key to 56 bits and secretly changed the S-boxes — people suspected a backdoor, but in 1990 it turned out the change protected against differential cryptanalysis. Approved as FIPS 46 in 1977; killed by the EFF's $250k "Deep Crack" machine in 1998.
      - Broken by brute force: Deep Crack 1998 (56 h) · 1999 (22 h)
    - 3DES — 1998 · Encrypt-Decrypt-Encrypt with K1 K2 K3
      - 📜 History: Walter Tuchman at IBM proposed running DES three times in 1978, because banks had millions of DES chips that couldn't be replaced. Merkle and Hellman showed in 1981 why two passes aren't enough (meet-in-the-middle). Standardized right after DES fell (ANSI X9.52 1998, FIPS 46-3 1999); lived on in card payments until NIST deprecated it in 2017.
      - encyption - decrypton - encryption
      - Slow · still 64-bit block → Sweet32 · disallowed after 2023
    - AES — 2001 (Rijndael) · 128-bit block · substitution-permutation network
      - 📜 History: NIST ran an open worldwide contest in 1997 instead of designing behind closed doors. 15 ciphers entered, 5 reached the final (MARS, RC6, Rijndael, Serpent, Twofish). Two Belgian cryptographers from Leuven, Joan Daemen and Vincent Rijmen, won in 2000 — "Rijndael" is their names joined. Published as FIPS 197 in 2001; the NSA approved it for TOP SECRET in 2003; Intel added AES-NI instructions in 2010.
      - Rounds: SubBytes · ShiftRows · MixColumns · AddRoundKey
      - Key Sizes
        - AES-128 — 16 bytes · 10 rounds · fastest · Widely used → TLS default · APIs · general-purpose encryption
        - AES-192 — 24 bytes · 12 rounds · rarely used
        - AES-256 — 32 bytes · 14 rounds · Higher security margin → banking · government · cloud
      - Hardware Acceleration
        - AES-NI
          - AES-NI = AES New Instructions.
          - Modern CPUs (Intel/AMD) have special built-in instructions specifically designed to execute AES operations.
      - Security
        - AES algorithm → no practical classical break known
        - Implementation risks
          - Timing attacks
            - Idea: Execution time can leak information about the secret key.
            - Fix: constant-time code · AES-NI
          - Cache attacks
            - Idea: CPU cache behavior can leak information about the secret key. Cache hits / misses leak the key
            - Fix: AES-NI · constant-time code
          - Power analysis
            - Power consumption leaks the key
            - Fix: masking · tamper-resistant hardware
        - Quantum Computing (Grover's algorithm)
          - AES-128 → ~2^64 quantum search complexity
          - AES-256 → ~2^128 quantum search complexity
      - Practical Engineering
        - Modes of Operation (deep dive → Modes of Operation below)
          - ECB → insecure for general-purpose data encryption
          - CBC → block chaining
          - CTR → counter-based encryption
          - GCM → authenticated encryption (confidentiality + integrity)
        - IV / Nonce Management
          - Must follow mode-specific uniqueness requirements
          - Never reuse a GCM nonce with the same key
        - Authentication
          - GCM → authentication tag detects tampering
        - Key Management
          - Secure key generation
          - Key storage (KMS / HSM)
          - Key rotation
          - Access control
  - Engine vs Modes (AES = engine · mode = how blocks are fed)
    - Name format: AES / mode / padding (e.g. AES/CBC/PKCS5Padding)
  - Padding
    - Padding exists because AES has a fixed block size of 16 bytes.
    - PKCS#7 — append N bytes of value N · full extra block if already aligned
    - Padding Oracle Attack
      - Server reveals valid/invalid padding through responses.
      - Attacker modifies ciphertext to infer plaintext.
      - Fix → Authenticate before decrypting · AES-GCM.
    - Padding requirements
      - ECB / CBC → Require padding for arbitrary-length data.
      - CTR / GCM → No padding required.
  - Modes of Operation
    - What each mode does
      - ECB 
        - Electronic Codebook
        -  AES encrypts the plaintext blocks directly
        - How it works
          - Plaintext and Ciphertext
          - P1 → AES encrypt → C1
          - P2 → AES encrypt → C2
          - P3 → AES encrypt → C3
      - CBC
        - Cipher Block Chaining
        -  XOR with previous ciphertext · random IV
        - How it works
          - Plaintext and Ciphertext
          - IV = Initialization Vector, an initial value supplied
          - IV ⊕ P1 → AES encrypt → C1
          - C1 ⊕ P2 → AES encrypt → C2
          - C2 ⊕ P3 → AES encrypt → C3
      - CTR
        - Counter
        - AES encrypts counters, then XOR with the plaintext
        - How it works
          - Nonce = Number used once.
          - counter is simply an incrementing number 
          - Nonce+Counter1 → AES encrypt → Keystream1 ⊕ P1 → C1
          - Nonce+Counter2 → AES encrypt → Keystream2 ⊕ P2 → C2
          - Nonce+Counter3 → AES encrypt → Keystream3 ⊕ P3 → C3
      - **GCM (Galois/Counter Mode)**
        - GCM adds authentication and integrity on top of CTR encryption.
        - **How it works**
            - **1. Initialize Counter**
                - `J0 = Nonce || 1`
                - `J0` is reserved for Authentication Tag generation.
            - **2. CTR Encryption**
                - First encryption block: `J1 = Nonce || 2`
                - Second encryption block: `J2 = Nonce || 3`
                - Third encryption block: `J3 = Nonce || 4`
                - `P1 XOR AES(Key, J1) → C1`
                - `P2 XOR AES(Key, J2) → C2`
                - `P3 XOR AES(Key, J3) → C3`
            - **3. GHASH (Authentication Hash)**
                - `AAD + C1 + C2 + C3 + Lengths → GHASH`
                - AAD = Additional Authenticated Data.
                - Lengths contains the bit lengths of AAD and Ciphertext.
                - Output → Hash value (S).
            - **4. Generate Authentication Tag**
                - `Hash value XOR AES(Key, J0) → Authentication Tag`
            - **5. Final Output**
                - `nonce (96-bit) + ciphertext + 128-bit tag`

        - **Important**
            - `J0` → Reserved for Authentication Tag generation.
            - `J1, J2, J3...` → Used for CTR encryption.
            - Counter values increment for each encryption block.
            - Maximum plaintext per message ≈ 64 GiB.
    - XTS (XEX-based Tweaked-codebook mode with ciphertext Stealing) — 2007 · Disk encryption only
      - How it works
        - Disk is divided into sectors (e.g., 4 KB).
        - Sector number → Tweak (provides sector-specific encryption).
        - P1 + Tweak + AES → C1
        - Identical plaintext in different sectors produces different ciphertext.
- Asymmetric (public + private key)
  - Diffie-Hellman 1976 — public-key idea & key exchange
    - A protocol for generating a shared key. It doesn't encrypt anything itself.
    - Asymmetric in how it works, and its result is used as a symmetric key.
    - How it works
      - Both sides agree on a public starting number.
      - Each side mixes its own secret number into it → sends the result.
      - Each side mixes its own secret number into what it received → same shared secret on both sides.
      - Shared secret → key derivation → AES key → encrypts the data

  - RSA — 1977 · factoring is hard
    - 📜 History: Ron Rivest, Adi Shamir and Leonard Adleman at MIT tried for a year to turn Diffie-Hellman's idea into real encryption.
    - One algorithm that can both encrypt and sign. Exists because DH only creates a shared key.
    - How it works
      - Key generation: Generate a public/private key pair.
      - Encrypt: Sender encrypts using receiver's public key → only receiver's private key can decrypt.
      - Sign: Sender signs using their private key → anyone can verify using sender's public key.
    - OAEP (Optimal Asymmetric Encryption Padding)
      - Adds fresh random data to the message before RSA encrypts it.
      - Without it: Same message → same ciphertext. Attacker encrypts guesses ("YES", "NO") with the public key and compares. A match reveals the message.
      - With it: "YES" → different ciphertext every time, so guesses never match.
      - Receiver decrypts with the private key → randomness is removed automatically. Tampered ciphertext is rejected.
    - Pros
      - Encrypts and signs. Supported almost everywhere (certificates, JWT RS256, bank APIs).
      - Very fast verify → good when one service signs and many verify.
    - Cons
      - ~1000× slower than AES.
      - Tiny messages only (RSA-2048 + OAEP ≈ 190 bytes).
      - Slow signing: Ed25519 signs ~20× faster, with 64-byte signatures (RSA-2048 = 256 bytes).
      - No forward secrecy: leaked private key → old recorded traffic can be decrypted.
      - Breakable by a large quantum computer (Shor's algorithm).

  - ElGamal — 1985
    - Diffie-Hellman turned into encryption. Rarely used today (e-voting, old PGP keys).
    - Ciphertext is 2× the message size → use RSA-OAEP or ECIES (Elliptic Curve Integrated Encryption Scheme) instead.
- Hybrid Encryption (Asymmetric for Key · Symmetric for Data)
  - **How it works**
    1. Receiver generates RSA public/private key pair and shares public key.
    2. Sender generates a random AES-256 key (32 bytes) and nonce (12 bytes).
    3. Sender encrypts actual data using AES-256-GCM → ciphertext + authentication tag.
    4. Sender encrypts AES key using receiver's RSA public key + OAEP.
    5. Sender sends all four components to receiver.
       - `encryptedKey` → `a83f91d2...c71e4b90`
       - `nonce` → `7f3a9c12d8e40561a2b7c930`
       - `ciphertext` → `9a2f81c4e7b3...d61f09a2`
       - `tag` → `b72e91c4a83d6f1025c8e7a91b4d3f60`
    6. Receiver decrypts AES key using RSA private key, then decrypts data using AES-GCM.
  - **AES-256-GCM produces three outputs**
    - **Ciphertext** → `8a91f2c4...`
      - Encrypted data.
      - Gives confidentiality.
    - **Nonce** → `7f3a9c12...`
      - 12 random bytes, not encrypted.
      - Unique input for encryption.
    - **Tag** → `b72e91c4...`
      - 16 bytes, not encrypted. Authentication proof.
      - Gives integrity + authenticity.
      - Generated using GHASH + AES and verified during decryption.
  - **Requires:** Correct receiver public key, typically verified using certificates.
  - **Limitation:** Static RSA key transport has no forward secrecy.
- Key Exchange
  - ECDH
    - Elliptic Curve Diffie-Hellman
    - Two sides agree on a shared secret over an open network. The secret itself is never sent.
    - How it works
      - `G` = public starting point on the curve
      - Alice: private `a` → sends `A = a·G`
      - Bob: private `b` → sends `B = b·G`
      - Alice computes `a·B`, Bob computes `b·A` → same shared secret
    - Important
      - 256-bit curve key ≈ 3072-bit RSA / DH security → smaller and faster.
      - No authentication on its own → needs a signature to stop a man-in-the-middle.
      - ECDH = keys can be long-term. ECDHE = new keys for every connection.
  - ECDHE — ephemeral keys per connection · forward secrecy
    - 📜 History: Elliptic-curve cryptography was proposed independently by Neal Koblitz and Victor Miller in 1985; Bernstein's Curve25519 (2005) made it fast and safe. After the 2013 Snowden leaks showed recorded traffic could be decrypted later, forward secrecy became a priority, and TLS 1.3 (RFC 8446, 2018) removed RSA key transport entirely.
  - TLS 1.3: no RSA key transport · RSA / ECDSA only sign
  - HKDF
    - HMAC-based Key Derivation Function (HMAC = Hash-based Message Authentication Code)
    - Turns one shared secret into several strong keys. Exists because a raw ECDH output is not uniformly random.
    - How it works
      - Extract: `HMAC(salt, shared secret) → PRK` (PRK = Pseudorandom Key)
      - Expand: `HMAC(PRK, info + counter) → Key1, Key2, ...`
      - `info` = label for the key's purpose → different label, different key
    - Important
      - TLS 1.3 uses it to derive separate client and server keys.
      - Not for passwords. It is fast, so guessing is fast → use Argon2 / bcrypt.
- Timeline: 1976 DH · 1977 DES, RSA · 1980 ECB, CBC · 1998 DES cracked · 2001 AES, CTR · 2007 GCM · 2018 TLS 1.3 AEAD-only · 2023 3DES disallowed
### Hashing
- Cryptographic Hashing
- Password Hashing
- HMAC
### Digital Signatures
- Proves who sent the data and that it was not changed. Does not hide the data.
- 📜 History: Diffie and Hellman described the idea in 1976. RSA made it practical in 1977. NIST published the first US standard, DSA, in 1994.
- How it works
  - Sign: `Hash(message) + Private key → Signature`
  - Verify: `Hash(message) + Signature + Public key → valid / invalid`
- RSA-PSS
  - Probabilistic Signature Scheme
  - RSA signature with a random salt, so signing the same message twice gives different signatures.
  - How it works
    - `Hash(message) + salt → PSS padding → encoded block`
    - `encoded block ^ d mod n → Signature` (`d` = private key)
  - Important
    - 256-byte signature with RSA-2048. Fast to verify, slow to sign.
    - Replaces the older PKCS#1 v1.5 padding in TLS 1.3 handshakes.
- ECDSA
  - Elliptic Curve Digital Signature Algorithm
  - Small signatures using elliptic curves. Used in TLS certificates and Bitcoin.
  - How it works
    - Pick a random nonce `k` → `r` = x-coordinate of `k·G`
    - `s = (hash + r × private key) / k`
    - Signature = `(r, s)` → 64 bytes on the P-256 curve
  - Nonce reuse attack
    - Idea: Two signatures with the same `k` reveal the private key (Sony PS3, 2010).
    - Fix: derive `k` from the message and private key (RFC 6979), or use Ed25519.
- Ed25519
  - Edwards-curve Digital Signature Algorithm on Curve25519
  - Modern default for signing. Used in SSH keys.
  - How it works
    - `Hash(secret prefix + message) → r` → no random number needed
    - `R = r·G`
    - `S = r + Hash(R + public key + message) × private key`
    - Signature = `(R, S)` → 64 bytes, public key = 32 bytes
### TLS & mTLS
### PKI & Certificates
- PKI = Public Key Infrastructure. The system that proves a public key really belongs to its owner.
- Exists because an attacker can send you their own public key and pretend to be the server.
- 📜 History: X.509 was published in 1988 for telecom directories. Netscape's SSL adopted it in the mid-1990s, which put certificates into every browser.
- X.509 Certificate
  - Standard format that binds a name to a public key.
  - Contains → domain name · public key · issuer · validity dates · CA signature
- CA
  - Certificate Authority
  - Trusted organization that checks ownership and signs certificates (Let's Encrypt, DigiCert).
- How it works
  - **1. Issue**
    - Server creates a key pair → sends a CSR (Certificate Signing Request) to the CA
    - CA checks domain ownership → signs the certificate
  - **2. Chain of Trust**
    - Root CA → signs Intermediate CA → signs Server certificate
    - Root certificates are already installed in the OS / browser.
  - **3. Verify**
    - Browser checks signature chain + domain name + expiry
  - **4. Revoke**
    - Stolen private key → CA cancels the certificate
    - CRL = Certificate Revocation List. OCSP = Online Certificate Status Protocol.
- Important
  - Root private key stays offline. Intermediates do the daily signing.
  - Expired certificates cause outages → automate renewal with ACME (Automatic Certificate Management Environment).
### Post-Quantum Cryptography
- Algorithms that run on normal computers but resist quantum attacks.
- Exists because Shor's algorithm on a large quantum computer breaks RSA, DH, ECDH, ECDSA and Ed25519.
- 📜 History: Peter Shor found the algorithm at Bell Labs in 1994. NIST opened a public contest in 2016 and published ML-KEM and ML-DSA in August 2024.
- ML-KEM
  - Module-Lattice-based Key-Encapsulation Mechanism (FIPS 203, earlier name Kyber)
  - Replaces ECDH for agreeing on a shared secret.
  - How it works
    - Receiver publishes a public key
    - Sender: `Encapsulate(public key) → ciphertext + shared secret`
    - Receiver: `Decapsulate(ciphertext, private key) → same shared secret`
  - Important
    - ML-KEM-768 → 1184-byte public key, 1088-byte ciphertext (X25519 = 32 bytes).
    - TLS runs it together with X25519 → safe if either one holds.
- ML-DSA
  - Module-Lattice-based Digital Signature Algorithm (FIPS 204, earlier name Dilithium)
  - Replaces RSA and ECDSA for signatures.
  - ML-DSA-65 → 3309-byte signature (ECDSA = 64 bytes) → larger TLS handshakes.
- Harvest now, decrypt later
  - Idea: Attacker records traffic today and decrypts it when quantum computers arrive.
  - Fix: move key exchange to ML-KEM first, signatures later.
- AES-256 stays safe. Only the asymmetric algorithms need replacing.
### Key Management (KMS / HSM)
### Secrets Management
### Data Protection & Privacy
### App Security (OWASP)
### DDoS & WAF

## Authentication
### Sessions & Cookies
### Tokens (JWT)
### OAuth 2.0
### OpenID Connect
### SAML & SSO
### MFA & Passkeys
### Service-to-Service Auth

## Authorization
### RBAC
### ABAC
### ReBAC (Zanzibar)
### Policy Engines
### Permission Caching & Revocation

## Database
### Storage Engines
### B+Tree vs LSM Tree
### Indexing
### Query Optimization
### Transactions & ACID
### Isolation Levels
### MVCC
### Locking
### Replication
### Partitioning
### Sharding
### Connection Pooling
### Backup & Recovery
### Schema Migrations
### Normalization & Denormalization
### Change Data Capture

## NoSQL & Data Stores
### Key-Value Stores
### Wide-Column Stores
### Document Stores
### Graph Databases
### Distributed SQL (NewSQL)
### Search Engines
### Time-Series Databases
### OLAP / Columnar Databases
### Object Storage
### Vector Databases
### Data Lakes & Lakehouse
### Data Modeling
### Choosing a Database

## Caching
### Cache Layers
### Caching Patterns
### Eviction Policies
### Cache Invalidation
### Cache Consistency
### Cache Stampede & Hot Keys
### Distributed Cache
### Redis
### Memcached

## Distributed Systems
### Failure Models
### Time & Clocks
### Logical Clocks
### Replication Models
### Quorums
### Consistency Models
### Conflict Resolution
### CRDTs & OT
### Partitioning & Consistent Hashing
### Consensus (Paxos / Raft)
### Leader Election
### Distributed Locks & Fencing
### Coordination (ZooKeeper / etcd)
### Failure Detection & Gossip
### Distributed Transactions
### Two-Phase Commit
### Sagas
### Idempotency
### Exactly-Once Semantics

## Messaging & Streaming
### Message Queues
### Pub/Sub
### Kafka
### Delivery Semantics
### Dead Letter Queues
### Event-Driven Architecture
### Event Sourcing
### CQRS
### Outbox Pattern
### Stream Processing
### Batch Processing
### Workflow Engines
### Job Scheduling

## Latency & Performance
### Measuring Latency (Percentiles)
### Tail Latency
### Queueing Theory
### Little's Law
### Latency Sources
### Latency Reduction Techniques
### Load Balancing Algorithms
### Profiling
### Load Testing
### Capacity Planning

## Resilience
### Timeouts
### Retries & Backoff
### Circuit Breakers
### Bulkheads
### Rate Limiting
### Load Shedding
### Backpressure
### Graceful Degradation
### Cascading Failures
### Disaster Recovery

## Architecture
### Monolith vs Microservices
### Domain-Driven Design
### API Design
### Service Discovery
### Multi-Tenancy
### Cell-Based Architecture
### Multi-Region
### Real-Time Collaboration
### Serverless

## Infrastructure & Operations
### Cloud (AWS)
### Containers
### Kubernetes
### Deployment Strategies
### Feature Flags
### Observability (Logs / Metrics / Traces)
### SLI / SLO / SLA
### Alerting & Incident Management
### Chaos Engineering
### Migrations at Scale
### Cost Optimization

## Building Blocks
### Rate Limiter
### Unique ID Generator
### URL Shortener
### Distributed Cache
### Key-Value Store
### Message Queue
### Notification Service
### Search & Typeahead
### Leaderboard
### Job Scheduler

## Design Problems
### News Feed
### Chat System
### Ticket Booking
### Payment System
### Ride Sharing
### File Storage & Sync
### Video Streaming
### Web Crawler
### Ad Click Aggregator
### Top-K
### Collaborative Editor
### Issue Tracker (Jira)
### Proximity Service
### Metrics & Monitoring

## AI Systems
### LLM Serving
### RAG
### Vector Search
### Agents
### Recommendation Systems

## Tech Lead Skills
### Interview Framework
### Design Docs & RFCs
### Trade-off Decisions
### Technical Strategy
### Project Delivery
### Behavioral Stories
### Low-Level Design (OOD)
