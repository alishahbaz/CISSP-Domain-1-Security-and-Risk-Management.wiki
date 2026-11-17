# CISSP Domain 1: Security and Risk Management

> **The most heavily weighted domain on the CISSP exam — approximately 16% of all questions.**

Welcome to the study wiki for **CISSP Domain 1: Security and Risk Management**. This domain establishes the foundational principles that underpin every other domain in the exam. It is deliberately broad: it covers the *why* and *how* of security as a professional discipline, from governance and ethics to risk analysis and supply chain management.

---

## ⚠️ Three Golden Rules

Before diving into any topic, internalize these three principles. They are the lens through which every CISSP exam question should be read.

| # | Rule | What It Means in Practice |
|---|------|--------------------------|
| 1 | **Security exists to support the business mission** | Security controls must be justified by business need. If a control impedes the mission without sufficient justification, it is wrong. |
| 2 | **Security strategy must align with business strategy** | Security decisions are driven by organizational goals, risk appetite, and legal obligations — not by technology preferences. |
| 3 | **Life safety is always the first priority** | When safety of people conflicts with any other security objective (including confidentiality), human life wins — every time. |

---

## Domain Overview Diagram

```mermaid
graph TD
    D1["🛡️ Domain 1\nSecurity & Risk Management\n~16% of Exam"]

    D1 --> P1["📘 Part 1\nInformation Security\nPrinciples"]
    D1 --> P2["📙 Part 2\nPrinciples of Risk"]

    P1 --> T1["Information Security\nConcepts — Five Pillars"]
    P1 --> T2["Security Governance"]
    P1 --> T3["Organizational Roles\n& Responsibilities"]
    P1 --> T4["Security Control\nFrameworks"]
    P1 --> T5["Due Care &\nDue Diligence"]
    P1 --> T6["Ethics"]

    P2 --> R1["Risk Management\nOverview"]
    P2 --> R2["Threat Modeling &\nRisk Assessment"]
    P2 --> R3["Risk Response\n& Controls"]
    P2 --> R4["Risk Monitoring\n& Reporting"]
    P2 --> R5["Supply Chain\nRisk Management"]

    style D1 fill:#1a1a2e,color:#ffffff,stroke:#4a90d9,stroke-width:3px
    style P1 fill:#16213e,color:#ffffff,stroke:#4a90d9,stroke-width:2px
    style P2 fill:#1a1a2e,color:#ffffff,stroke:#e07b39,stroke-width:2px
    style T1 fill:#0f3460,color:#ffffff,stroke:#4a90d9
    style T2 fill:#0f3460,color:#ffffff,stroke:#4a90d9
    style T3 fill:#0f3460,color:#ffffff,stroke:#4a90d9
    style T4 fill:#0f3460,color:#ffffff,stroke:#4a90d9
    style T5 fill:#0f3460,color:#ffffff,stroke:#4a90d9
    style T6 fill:#0f3460,color:#ffffff,stroke:#4a90d9
    style R1 fill:#3d1a00,color:#ffffff,stroke:#e07b39
    style R2 fill:#3d1a00,color:#ffffff,stroke:#e07b39
    style R3 fill:#3d1a00,color:#ffffff,stroke:#e07b39
    style R4 fill:#3d1a00,color:#ffffff,stroke:#e07b39
    style R5 fill:#3d1a00,color:#ffffff,stroke:#e07b39
```

---

## 📘 Part 1: Information Security Principles

Part 1 builds the conceptual and governance foundation. These topics explain *what security is*, *who is responsible*, and *how organizations structure and measure it*.

```mermaid
mindmap
  root((Information
    Security
    Principles))
    Five Pillars
      Confidentiality
      Integrity
      Availability
      Authenticity
      Non-Repudiation
    Governance
      Policies
      Standards
      Procedures
      Guidelines
      Compliance
    Roles
      Board / Senior Mgmt
      CISO
      Data Owner
      Data Custodian
      End User
    Frameworks
      ISO 27001
      NIST CSF
      COBIT
      SOC 2
    Due Care & Diligence
      Prudent Person Rule
      Legal Liability
      Negligence
    Ethics
      ISC2 Code of Ethics
      Four Canons
      Computer Ethics
```

### Topics in This Section

| Topic | Description | Wiki Page |
|-------|-------------|-----------|
| **Information Security Concepts** | The Five Pillars (CIA + Authenticity & Non-Repudiation), security definitions, and foundational concepts | [Information Security Concepts](Information-Security-Concepts) |
| **Security Governance** | Policies, standards, procedures, guidelines, and how governance aligns security with business | [Security Governance](Security-Governance) |
| **Organizational Roles & Responsibilities** | Who owns what: CISO, data owners, custodians, users, and the board | [Organizational Roles and Responsibilities](Organizational-Roles-and-Responsibilities) |
| **Security Control Frameworks** | ISO 27001, NIST CSF, COBIT, SOC 2, and how to select and apply frameworks | [Security Control Frameworks](Security-Control-Frameworks) |
| **Due Care & Due Diligence** | Legal standards of care, the prudent person rule, and organizational liability | [Due Care and Due Diligence](Due-Care-and-Due-Diligence) |
| **Ethics** | The ISC² Code of Ethics, four canons, and professional obligations | [Ethics](Ethics) |

---

## 📙 Part 2: Principles of Risk

Part 2 covers risk as a continuous management discipline. Risk is never fully eliminated — it is *managed*. This section covers the full lifecycle from identifying threats to monitoring residual risk in your supply chain.

### The Risk Management Lifecycle

```mermaid
flowchart LR
    A["🖼️ Frame / Context\n─────────────\nDefine risk appetite\nIdentify constraints\nEstablish scope"]
    B["🔍 Assess\n─────────────\nIdentify threats\n& vulnerabilities\nCalculate likelihood\n& impact"]
    C["⚙️ Respond / Treat\n─────────────\nAvoid · Transfer\nMitigate · Accept\nImplement controls"]
    D["📊 Monitor\n─────────────\nTrack residual risk\nReview control\neffectiveness\nReport to leadership"]

    A --> B --> C --> D
    D -->|"Continuous\nCycle"| A

    style A fill:#1b4332,color:#ffffff,stroke:#52b788,stroke-width:2px
    style B fill:#1a3a5c,color:#ffffff,stroke:#4a90d9,stroke-width:2px
    style C fill:#3d1a00,color:#ffffff,stroke:#e07b39,stroke-width:2px
    style D fill:#3b1f5e,color:#ffffff,stroke:#9b72cf,stroke-width:2px
```

### Topics in This Section

| Topic | Description | Wiki Page |
|-------|-------------|-----------|
| **Risk Management Overview** | Risk concepts, terminology, risk appetite vs. tolerance vs. threshold, and management frameworks (NIST RMF, ISO 31000) | [Risk Management Overview](Risk-Management-Overview) |
| **Threat Modeling & Risk Assessment** | Attack surface analysis, threat modeling methodologies (STRIDE, PASTA, DREAD), qualitative vs. quantitative risk analysis, ALE/ARO/SLE | [Threat Modeling and Risk Assessment](Threat-Modeling-and-Risk-Assessment) |
| **Risk Response & Controls** | The four treatment strategies, control categories (administrative, technical, physical) and types (preventive, detective, corrective) | [Risk Response and Controls](Risk-Response-and-Controls) |
| **Risk Monitoring & Reporting** | KRIs, KPIs, continuous monitoring, risk registers, and communicating risk to senior leadership | [Risk Monitoring and Reporting](Risk-Monitoring-and-Reporting) |
| **Supply Chain Risk Management** | Third-party risk, vendor assessments, SCRM frameworks, hardware/software integrity, and contractual controls | [Supply Chain Risk Management](Supply-Chain-Risk-Management) |

---

## 🎯 Exam Tips

> The CISSP is a **management certification**, not a technical certification. Read every question through that lens.

```mermaid
flowchart TD
    Q["📋 CISSP Exam Question"]

    Q --> A{"Is someone's\nsafety at risk?"}
    A -->|Yes| SAFE["✅ Choose the option\nthat protects life first"]
    A -->|No| B{"Does one option\nsupport the business\nmission better?"}
    B -->|Yes| BIZ["✅ Choose the option\naligned with business goals"]
    B -->|No| C{"Which option reflects\nbest practice for a\nsecurity manager?"}
    C --> MGR["✅ Think: what would a\nprudent, senior security\nmanager recommend?"]

    style Q fill:#1a1a2e,color:#ffffff,stroke:#4a90d9,stroke-width:2px
    style SAFE fill:#1b4332,color:#ffffff,stroke:#52b788
    style BIZ fill:#1a3a5c,color:#ffffff,stroke:#4a90d9
    style MGR fill:#3b1f5e,color:#ffffff,stroke:#9b72cf
```

### Key Advice

| Tip | Detail |
|-----|--------|
| 🏢 **Think like a manager** | You are a senior security professional advising the business — not a technician fixing a firewall. Answers should reflect strategic, governance-level thinking. |
| 🧠 **Apply, don't memorize** | CISSP questions test your ability to *apply* knowledge to scenarios. Memorizing definitions is not enough — understand the *why*. |
| 📋 **Cover the full outline** | Domain 1 is broad. Do not skip any section. The exam will pull from all corners of the outline, including ethics and supply chain. |
| ⚖️ **Weigh all options** | There are often two "correct" answers — one technically correct and one *more correct* from a management perspective. Always choose the management-oriented answer. |
| 🔄 **Risk is never zero** | Any answer suggesting risk can be *eliminated* is almost certainly wrong. Risk is managed, accepted, transferred, or avoided — never eliminated. |
| 📜 **Policies before technology** | When asked what to do first in a security program, the answer is almost always policy/governance — not buying a tool or deploying a control. |

---

## 📖 How to Use This Wiki

1. **Start here** — read this page to understand the structure of Domain 1.
2. **Follow Part 1** — work through the six foundational topics in order.
3. **Continue with Part 2** — move through the five risk management topics.
4. **Review diagrams** — each page includes Mermaid diagrams to reinforce concepts visually.
5. **Return to exam tips** — before practice exams, re-read the tips above to reset your mindset.

---

*This wiki is a study resource for the CISSP certification exam. It is organized around the official ISC² CISSP Exam Outline for Domain 1: Security and Risk Management.*
