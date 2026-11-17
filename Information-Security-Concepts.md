# Information Security Concepts — The Five Pillars

> **CISSP Domain 1 — Security and Risk Management**
> This page covers the foundational pillars that underpin every security decision and control.

---

## The Five Pillars of Information Security

```mermaid
mindmap
  root((Information Security))
    Confidentiality
      Privacy
      Secrecy
      Encryption
    Integrity
      Data Integrity
      System Integrity
      Hashing
    Availability
      Resilience
      Redundancy
      BCP/DR
    Authenticity
      Digital Signatures
      Identity Verification
    Non-Repudiation
      PKI
      Blockchain
      Protected Logs
```

---

## 1. Confidentiality

**Definition:** Protection of sensitive assets from improper or unauthorized disclosure.

> ⚠️ **All security begins with establishing an information security policy.** Without a defined policy, there is no baseline to enforce or measure against.

### Privacy vs. Secrecy

| Concept | Applies To | Example |
|---------|-----------|---------|
| **Privacy** | Individuals | Personal health records, financial data |
| **Secrecy** | Governments / Military | Classified intelligence, defence programs |

### Types of Breaches

**Intentional Breaches:**
- **Overt** — open, deliberate theft or disclosure (e.g., a disgruntled employee exfiltrating data)
- **Covert** — hidden, subtle access (e.g., insider quietly reading files they shouldn't)

**Accidental Breaches:**
- Lost or stolen laptop containing unencrypted data
- Email sent to wrong recipient
- Misconfigured cloud storage bucket exposed publicly

### Effects of Confidentiality Breaches
- 💰 Financial fines and legal penalties
- ⚖️ Regulatory sanctions (GDPR, HIPAA)
- 📉 Lost business opportunities and competitive disadvantage
- 🏢 Reputational damage and loss of customer trust

### Enforcement Mechanisms

| Control | Description |
|---------|-------------|
| **Encryption** | Renders data unreadable without the correct key |
| **Data Masking** | Obscures specific data fields (e.g., showing only last 4 digits of a card) |
| **Obfuscation** | Makes data less meaningful or harder to interpret |
| **Tokenization** | Replaces sensitive data with a non-sensitive placeholder token |

---

## 2. Integrity

**Definition:** Assurance of the **accuracy and precision** of data, and of the systems and processes that handle that data.

### Two Dimensions of Integrity

```mermaid
graph LR
    A[Integrity] --> B[Data Integrity\nAccuracy of stored data]
    A --> C[System & Process Integrity\nAccuracy of processing systems]
    B --> D[Change Control\nVersion Control]
    C --> D
```

### Types of Breaches
- **Unauthorized modifications** — intentional tampering, fraud
- **Accidental changes** — human error, software bugs
- **Transmission errors** — bit flips, packet corruption

### Effects of Integrity Breaches
- 🚑 **Life safety issues** — corrupted medical records, faulty control systems
- 🏭 **Equipment damage** — incorrect industrial process parameters
- 📋 **Breach of contract** — delivering inaccurate reports or calculations
- 🤝 **Loss of trust** — stakeholders lose confidence in data-driven decisions

### Enforcement Mechanisms

| Control | How It Works |
|---------|-------------|
| **Parity bits** | Single-bit error detection in transmission |
| **Checksums** | Numeric value calculated from data to detect changes |
| **Check digits** | Validation digits in identifiers (e.g., ISBN, credit card numbers) |
| **Header / Trailer records** | Batch processing validation — total counts and sums |
| **Hashing** | One-way cryptographic fingerprint of data |
| **Digital signatures** | Cryptographic proof of both integrity AND authenticity |

> 🔗 **Link to Authenticity:** Integrity and authenticity are closely coupled — a digital signature proves data has not changed (integrity) **and** confirms who signed it (authenticity).

---

## 3. Availability

**Definition:** Ensuring systems, data, and services are accessible to authorized users at the **required level** — not necessarily 100% uptime, but whatever the business needs.

### Types of Availability

| Type | Example | High-Availability Target |
|------|---------|--------------------------|
| **Data** | Database accessible for queries | Replication, backups |
| **Networks** | WAN connectivity | "Five nines" (99.999% ≈ 5 min/year downtime) |
| **Systems** | Application servers running | Clustering, load balancing |
| **Processes** | Business workflows operating | BCP / DR plans |
| **People** | Key staff available | Cross-training, succession planning |

### Types of Breaches

**Deliberate:**
- Denial of Service (DoS) / Distributed DoS (DDoS)
- Ransomware locking files or systems
- Sabotage by insiders or external actors
- Malware causing system crashes

**Accidental:**
- Misconfiguration causing service outages
- Human error (accidental deletion)
- Hardware failure

### Effects of Availability Breaches
- 🚑 Life safety issues (hospital systems, emergency services)
- 💸 Business interruption and revenue loss
- ⚖️ Regulatory violations (SLA / uptime obligations)
- 📋 Breach of contract

### Enforcement Mechanisms
- **Threat identification** — understanding what can cause downtime
- **Security policies** — defined uptime requirements and responsibilities
- **Architecture review** — identifying and eliminating single points of failure (SPOF)
- **Access controls** — preventing unauthorized modification or deletion
- **Cross-training** — no single person holds critical knowledge
- **Succession plans** — leadership continuity for key roles

> 🔑 **Key concepts associated with Availability:** criticality, resilience, redundancy, failover, Business Continuity Planning (BCP), Disaster Recovery (DR)

---

## 4. Authenticity

**Definition:** Ensuring the **genuineness** of data, documents, communications, and identities.

> Authenticity answers the question: *"Is this really what/who it claims to be?"*

### Key Points
- Closely related to, but distinct from, Integrity
- **Digital signatures** provide **both** integrity (data unchanged) AND authenticity (origin verified)
- Critical use cases:
  - Software patches — ensuring updates come from legitimate vendors
  - Communications — verifying the actual sender of a message or email
  - Identity verification — confirming a person or system is who it claims to be

---

## 5. Non-Repudiation

**Definition:** Removing the ability of a party to **deny involvement** in a transaction or communication — establishing proof that links an action to a specific individual or entity.

> *"I never sent that email."* Non-repudiation makes this claim impossible to sustain.

### Why It Matters
- Foundation of **trust** in electronic transactions
- Essential for **e-commerce** — binding parties to agreements
- Legal admissibility of electronic evidence

### Enforcement Mechanisms

| Control | How It Supports Non-Repudiation |
|---------|--------------------------------|
| **Access controls (no shared IDs)** | Uniquely ties actions to a specific identity |
| **Digital signatures** | Cryptographically binds sender identity to content |
| **Blockchain** | Immutable, timestamped distributed ledger |
| **Protected logs (WORM storage)** | Write-Once-Read-Many; logs cannot be altered |
| **PKI (Public Key Infrastructure)** | Certificate-based identity verification |

---

## Pillar Relationship Diagram

```mermaid
graph TD
    C[Confidentiality\nProtect from disclosure] --> T[Trust]
    I[Integrity\nAccuracy & precision] --> T
    A[Availability\nAccessible when needed] --> T
    AU[Authenticity\nGenuineness confirmed] --> I
    AU --> NR[Non-Repudiation\nProof of involvement]
    I --> NR
    T --> S[Secure & Trustworthy\nInformation Environment]
    NR --> S

    style C fill:#4A90D9,color:#fff
    style I fill:#27AE60,color:#fff
    style A fill:#E67E22,color:#fff
    style AU fill:#8E44AD,color:#fff
    style NR fill:#C0392B,color:#fff
    style T fill:#2C3E50,color:#fff
    style S fill:#1ABC9C,color:#fff
```

---

## 🗝️ Key Takeaways

> **The Five Pillars — CIA + AN:**
> - **C**onfidentiality — prevent unauthorized disclosure
> - **I**ntegrity — maintain accuracy and precision
> - **A**vailability — ensure access at the required level
> - **A**uthenticity — confirm genuineness
> - **N**on-repudiation — prevent denial of involvement
>
> All five work together. A breach of one often leads to breaches of others.
>
> **All security starts with policy.** You cannot enforce what you have not defined.

---

## 📝 Exam Tips

> 💡 **Tip 1:** The classic CIA triad (Confidentiality, Integrity, Availability) is the core. Authenticity and Non-Repudiation are often tested as extensions or separate concepts.

> 💡 **Tip 2:** **Digital signatures** provide BOTH integrity AND authenticity — a favorite exam trick question asking which one alone it provides.

> 💡 **Tip 3:** Availability does NOT mean 100% uptime. It means the **required** level of availability as defined by business needs.

> 💡 **Tip 4:** Non-repudiation requires **unique** identities — shared accounts destroy non-repudiation. Shared IDs = cannot prove who did what.

> 💡 **Tip 5:** The difference between Privacy and Secrecy — Privacy protects **individuals**, Secrecy protects **organizations/governments**.

> 💡 **Tip 6:** Hashing verifies integrity but NOT authenticity on its own. You need a **digital signature** (hash + private key encryption) for authenticity.

---

*Previous: [Home](Home) | Next: [Security Governance](Security-Governance)*
