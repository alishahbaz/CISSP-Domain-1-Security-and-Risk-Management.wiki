# Organizational Roles and Responsibilities

> **CISSP Domain 1 — Security and Risk Management**
> Understanding who owns data, who is responsible for protecting it, and who oversees compliance is one of the most heavily tested areas of the CISSP exam. Master these distinctions.

---

## Ownership vs. Responsibility

Two concepts that are frequently confused — and frequently tested:

| Concept | Meaning | Implication |
|---------|---------|-------------|
| **Ownership** | Accountability and final say | The owner is legally and organizationally answerable |
| **Responsibility** | Actually performing the function | The responsible party carries out the work |

> 🔑 **An owner can delegate responsibility — but cannot delegate accountability.**
> The Information Owner remains accountable even if they ask IT to manage backups on their behalf.

---

## The RACI Model

RACI is a responsibility assignment framework used to clarify who does what for any given activity.

| Letter | Stands For | Meaning |
|--------|-----------|---------|
| **R** | Responsible | Does the work — carries out the task |
| **A** | Accountable | Owns the outcome — has final say and is answerable |
| **C** | Consulted | Provides input — two-way communication |
| **I** | Informed | Kept up-to-date — one-way communication |

> ⚠️ **Rule:** There can only be **one Accountable** per task. Multiple Accountables = no accountability.

### RACI Example: Writing an Information Security Policy

| Task: Write Security Policy | Board | Senior Manager | Security Manager | HR |
|-----------------------------|-------|---------------|------------------|----|
| Approve final policy | **A** | C | C | I |
| Own the policy content | I | **A** | C | C |
| Draft the policy | I | I | **R** | C |
| Provide HR/legal input | I | I | C | **R** |

---

## Corporate Structure

### Typical Organizational Hierarchy

```mermaid
graph TD
    CEO[👤 CEO\nChief Executive Officer] --> Sales[📈 Sales\nVP Sales]
    CEO --> Finance[💰 Finance\nCFO]
    CEO --> HR[👥 Human Resources\nCHRO]
    CEO --> Ops[⚙️ Operations\nCOO]
    CEO --> IT[🖥️ Information Technology\nCIO]

    Sales --> SystemA[CRM System\nSystem Owner: VP Sales]
    Finance --> SystemB[ERP / Finance System\nSystem Owner: CFO]
    HR --> SystemC[HRIS System\nSystem Owner: CHRO]
    IT --> Infra[Infrastructure\nNetworks, Servers, Storage]

    style CEO fill:#2C3E50,color:#fff
    style IT fill:#2980B9,color:#fff
    style Infra fill:#7F8C8D,color:#fff
```

### IT as Foundation — Not a Silo

IT provides the **platform** upon which all other business functions operate. It is not a stand-alone business unit — it enables every other department.

### The Shadow IT Problem

> ⚠️ **Shadow IT** refers to systems, devices, software, or services used within an organization **without explicit IT department approval**.

| Risk | Description |
|------|-------------|
| **Security gaps** | Unapproved tools may lack security controls |
| **Data leakage** | Sensitive data stored in unapproved cloud services |
| **Compliance violations** | Data leaving controlled environments |
| **No visibility** | IT cannot protect what it doesn't know exists |
| **Orphaned access** | Accounts in shadow systems not removed when staff leave |

---

## Key Roles and Descriptions

| Role | Description | Key Points |
|------|-------------|-----------|
| **Information Owner** | Responsible for protecting information through its entire lifecycle | Must be a **senior manager**; legally accountable; defines classification and access requirements |
| **System Owner** | Owns the business system that processes information | Usually the **business unit** head (not IT); decides what systems to use and for what purpose |
| **IT / Data Custodian** | Manages the technical protection of data on behalf of the owner | Executes backups, manages access controls, implements changes — **on behalf of** the owner, not autonomously |
| **Security Manager** | Acts as advisor and consultant to information and system owners | Provides security guidance, assesses risk, recommends controls — not an owner of data or systems |
| **Users** | Personnel who access and use data in the course of their duties | Accountable for **proper use** of data they access; must know and follow policies |
| **Auditors** | Independent reviewers who verify controls are in place and working | "Eyes and ears of management"; provide objective assurance; should have **no operational conflicts** |
| **Developers** | Build and maintain software and systems | Work under direction of the **system owner**; must follow secure coding standards |

---

## Information Owner vs. System Owner

This distinction is critical for the exam. They can be the same person — but the roles are fundamentally different.

```mermaid
graph TD
    Customer[👤 Customer Data\nInformation Owner: VP Customer Success] --> CRM[CRM System\nSystem Owner: VP Sales]
    Customer --> ERP[ERP / Finance System\nSystem Owner: CFO]
    Customer --> Support[Support Ticketing System\nSystem Owner: VP Operations]

    IO[Information Owner\nEnsures consistent protection\nof Customer Data\nacross ALL systems] -.->|Oversight| CRM
    IO -.->|Oversight| ERP
    IO -.->|Oversight| Support

    style Customer fill:#2980B9,color:#fff
    style IO fill:#8E44AD,color:#fff
    style CRM fill:#27AE60,color:#fff
    style ERP fill:#27AE60,color:#fff
    style Support fill:#27AE60,color:#fff
```

### Key Distinction

| Aspect | Information Owner | System Owner |
|--------|------------------|-------------|
| **Primary concern** | The data itself | The system that holds the data |
| **Scope** | Data across **all** systems that store/process it | One specific system |
| **Accountability** | Classification, access policy, lifecycle | System functionality, procurement, use |
| **Typical role** | Senior business manager (VP, Director) | Business unit head whose team uses the system |

> 🔑 **Important:** The Information Owner is responsible for the **same data** regardless of which system it resides in. The CFO, for example, owns financial data stored in the ERP, the CRM, the data warehouse, and any spreadsheets — everywhere.

> 🔑 **Dual Role:** An Information Owner **can also be** a System Owner. The CFO who owns financial data may also own the financial system (ERP). This is common.

---

## Reporting Structure

### The CISO Reporting Dilemma

```mermaid
graph TD
    CEO[👤 CEO] --> CIO[🖥️ CIO]
    CEO --> CISO_ideal[🛡️ CISO\nIdeal: Reports to CEO]
    CIO --> CISO_common[🛡️ CISO\nCommon: Reports to CIO]

    CISO_ideal -->|Best practice\nFull independence| Outcome1[No conflict of interest\nDirect board access]
    CISO_common -->|Practical reality\nPotential conflict| Outcome2[IT priorities may\ncompete with security]

    style CISO_ideal fill:#27AE60,color:#fff
    style CISO_common fill:#E67E22,color:#fff
    style Outcome1 fill:#D5F5E3
    style Outcome2 fill:#FDEBD0
```

| Reporting Line | Pros | Cons |
|----------------|------|------|
| **CISO → CEO** | Full independence, no conflict of interest, direct board visibility | Rare in practice; requires CEO engagement |
| **CISO → CIO** | Common, practical; CIO understands technology | Potential conflict — IT and Security priorities can clash |
| **CISO → CFO** | Risk-focused framing; budget visibility | CFO may not have IT/security context |

> 💡 **Exam guidance:** Understand that the ideal is reporting to CEO, but acknowledge the practical reality of reporting to CIO. Know the limitations and how to work within them effectively.

---

## 🗝️ Key Takeaways

> **Critical role distinctions:**
> - **Information Owner** = accountability for the data (must be a senior manager)
> - **System Owner** = accountability for the system (usually business unit, not IT)
> - **IT Custodian** = executes technical controls *on behalf of* the owner
> - **Security Manager** = advisor and consultant; does NOT own data or systems
> - **Auditors** = independent verifiers; must have no operational conflict of interest
>
> **RACI rule:** Only **one Accountable** per task. Multiple = no one is really accountable.
>
> **Ownership cannot be delegated away** — only responsibility can.

---

## 📝 Exam Tips

> 💡 **Tip 1:** This section is **heavily tested**. Expect multiple scenario questions asking which role should do X or who is accountable for Y.

> 💡 **Tip 2:** The Information Owner **must be a senior manager** — not an IT person. If a question asks who should classify data, the answer is the business owner, not the IT team.

> 💡 **Tip 3:** The IT Custodian manages controls **on behalf of** the owner. The Custodian does not make policy decisions about the data.

> 💡 **Tip 4:** Security Manager = **advisor**. The Security Manager does not own data, systems, or make final business decisions. They recommend and guide.

> 💡 **Tip 5:** Auditors must be **independent** — an auditor who is also responsible for operating a control they are auditing is a conflict of interest.

> 💡 **Tip 6:** Users are accountable for **appropriate use** of data they access. "I didn't know" is not a defense if they signed an acceptable use policy.

> 💡 **Tip 7:** An Information Owner CAN also be a System Owner — this is a common exam trap. The roles are different even when held by the same person.

---

*Previous: [Security Governance](Security-Governance) | Next: [Security Control Frameworks](Security-Control-Frameworks)*
