# Security Control Frameworks

> **CISSP Domain 1 — Security and Risk Management**
> Frameworks provide a structured, authoritative foundation for building and measuring a security program. They ensure completeness, enable external validation, and provide a common language for security discussions.

---

## Why Use Frameworks?

Rather than building a security program from scratch — potentially missing critical areas — frameworks provide:

| Benefit | Description |
|---------|-------------|
| **Authoritative** | Internationally recognized standards developed by experts; gives credibility to your program |
| **Auditable** | Third-party verifiable; external auditors know how to assess against them |
| **Holistic** | Comprehensive coverage across all security domains — you're less likely to miss something |
| **Benchmarkable** | Enables comparison against peers and industry standards |

> 🎯 **The core question frameworks answer:** *"Are we doing the right things the right way?"*

---

## Gap Analysis

Before implementing a framework, you must understand where you stand today versus where you need to be.

```mermaid
graph LR
    CS[📍 Current State\nExisting controls\nCurrent maturity\nKnown gaps] --> GA{Gap Analysis\nWhat's missing?\nWhat's inadequate?\nWhat's excessive?}
    GA --> DS[🎯 Desired State\nFramework requirements\nBusiness objectives\nRisk appetite]

    GA --> SP[Security Program\nProjects to close the gap]

    SP --> P1[Project 1\nHigh priority gaps]
    SP --> P2[Project 2\nMedium priority gaps]
    SP --> P3[Project 3\nLow priority gaps]

    P1 --> T[Tasks & Activities]
    P2 --> T
    P3 --> T

    style CS fill:#E74C3C,color:#fff
    style DS fill:#27AE60,color:#fff
    style GA fill:#F39C12,color:#fff
    style SP fill:#2980B9,color:#fff
```

### The Program Hierarchy

```
Security Program (strategic — closes the gap over time)
  └── Projects (tactical — specific improvements)
        └── Tasks / Activities (operational — day-to-day work)
```

### Maturity Assessment

Many frameworks incorporate a **maturity model** — a scale from initial/ad-hoc processes through to optimized/continuous improvement:

| Level | Description |
|-------|-------------|
| **1 — Initial** | Ad hoc, reactive, undocumented |
| **2 — Managed** | Basic processes exist; reactive to incidents |
| **3 — Defined** | Documented, standardized processes; proactive |
| **4 — Quantitatively Managed** | Measured and controlled with metrics |
| **5 — Optimizing** | Continuous improvement; feedback loops active |

---

## Major Security Frameworks

| Framework | Full Name | Description | Key Focus |
|-----------|-----------|-------------|-----------|
| **ISO 27001** | Information Security Management Systems | Mandatory requirements (uses "shall") for an ISMS | What **must** be in a security management program |
| **ISO 27002** | Code of Practice for Information Security Controls | Recommended guidance (uses "should") for implementing 27001 | **How** to implement ISO 27001 controls |
| **ISO 27005** | Information Security Risk Management | Comprehensive risk management guidance | Systematic risk identification, assessment, and treatment |
| **ISO 27037** | Guidelines for Digital Evidence | Handling of digital evidence | Forensics — identification, collection, acquisition, preservation |
| **ISO 27050** | Electronic Discovery | eDiscovery processes | Legal discovery of electronically stored information |
| **NIST SP 800 Series** | National Institute of Standards & Technology Special Publications | Free US government standards and frameworks | Risk management (800-30), controls (800-53), configuration |
| **PCI-DSS** | Payment Card Industry Data Security Standard | Industry standard for payment card data protection | Cardholder data security; merchant compliance |
| **COBIT** | Control Objectives for Information and Related Technologies | IT governance and management framework | Aligning IT processes with business goals |
| **FedRAMP** | Federal Risk and Authorization Management Program | Standardized risk assessment for cloud services | Cloud security for US federal government procurement |
| **SABSA** | Sherwood Applied Business Security Architecture | Business-driven enterprise security architecture | Tracing security requirements from business attributes |
| **FISMA** | Federal Information Security Modernization Act | US federal law for government information security | US government agency compliance and risk management |

---

## The ISO 27000 Family

The ISO 27000 series is a comprehensive, interrelated suite of standards. Understanding the relationship between them is essential.

```mermaid
graph TD
    ISO27000[📚 ISO 27000\nOverview & Vocabulary\nDefines all terms\nand concepts] --> ISO27001

    ISO27001[⚙️ ISO 27001\nISMS Requirements\nMANDATORY — uses shall\nCertifiable standard] --> ISO27002[🛠️ ISO 27002\nCode of Practice\nRECOMMENDED — uses should\nImplementation guidance]

    ISO27001 --> ISO27005[⚠️ ISO 27005\nRisk Management\nComprehensive risk\nidentification & treatment]

    ISO27001 --> ISO27037[🔍 ISO 27037\nDigital Evidence\nForensic handling\nof digital evidence]

    ISO27001 --> ISO27050[⚖️ ISO 27050\nElectronic Discovery\neDiscovery processes\nfor legal proceedings]

    style ISO27000 fill:#2C3E50,color:#fff
    style ISO27001 fill:#2980B9,color:#fff
    style ISO27002 fill:#27AE60,color:#fff
    style ISO27005 fill:#E67E22,color:#fff
    style ISO27037 fill:#8E44AD,color:#fff
    style ISO27050 fill:#C0392B,color:#fff
```

### ISO 27001 vs. ISO 27002 — The Critical Distinction

| | ISO 27001 | ISO 27002 |
|--|-----------|-----------|
| **Language** | "The organization **shall**…" | "The organization **should**…" |
| **Nature** | Mandatory requirements | Recommended guidance |
| **Certifiable?** | ✅ Yes — organizations can be certified | ❌ No — guidance only |
| **Purpose** | Defines what a compliant ISMS must include | Explains how to implement those requirements |
| **Annex A** | Lists 93 controls (reference) | Provides detailed guidance on each control |

> 💡 **Memory tip:** 27001 = **1** mandatory standard. 27002 = **2**nd step — how to do it.

---

## Framework Selection Considerations

When choosing which framework(s) to adopt:

```mermaid
graph TD
    Q1{What industry\nare you in?} -->|Financial services| COBIT
    Q1 -->|Payment processing| PCI
    Q1 -->|US Federal Gov| FISMA
    Q1 -->|General / Global| ISO[ISO 27001/27002]
    Q1 -->|Cloud-heavy US Gov| FED[FedRAMP]

    Q2{Need certification?} -->|Yes| ISO27001C[ISO 27001 Certification]
    Q2 -->|No| ISO27002G[ISO 27002 Guidance]

    Q3{Building from scratch\nor improving?} -->|Starting fresh| SABSA2[SABSA Architecture Framework]
    Q3 -->|Improving existing| NIST[NIST SP 800 Series]

    style ISO fill:#2980B9,color:#fff
    style PCI fill:#E67E22,color:#fff
    style FISMA fill:#C0392B,color:#fff
    style COBIT fill:#27AE60,color:#fff
```

---

## 🗝️ Key Takeaways

> **Frameworks provide structure, credibility, and completeness:**
> - Gap analysis maps your **current state** to your **desired state**; the security program closes that gap
> - **ISO 27001** = mandatory "shall" requirements — certifiable
> - **ISO 27002** = recommended "should" guidance — how to implement 27001
> - NIST SP 800 series is free and widely used in the US
> - PCI-DSS is specifically for payment card data security
> - No single framework covers everything — many organizations use multiple frameworks together
> - Maturity models help measure progress over time

---

## 📝 Exam Tips

> 💡 **Tip 1:** **ISO 27001 vs. ISO 27002** is a high-frequency exam topic. 27001 = mandatory "shall" + certifiable. 27002 = guidance "should" + not certifiable.

> 💡 **Tip 2:** The ISO 27000 series begins with ISO 27000 — the vocabulary/overview document. All other standards in the series use the terminology defined there.

> 💡 **Tip 3:** **NIST SP 800-30** = risk assessment guide. **NIST SP 800-53** = security and privacy controls. Know these two specifically.

> 💡 **Tip 4:** **PCI-DSS** applies to anyone who processes, stores, or transmits cardholder data — not just banks. Merchants, processors, and service providers all fall under it.

> 💡 **Tip 5:** **COBIT** focuses on **IT governance** — aligning IT with business goals. It is not purely a security framework; it's broader IT management.

> 💡 **Tip 6:** **SABSA** is the answer when a question asks about building security requirements from **business attributes** or a business-driven security architecture.

> 💡 **Tip 7:** Gap analysis comes **before** selecting projects. You must know where you are before you can plan where to go.

---

*Previous: [Organizational Roles and Responsibilities](Organizational-Roles-and-Responsibilities) | Next: [Due Care and Due Diligence](Due-Care-and-Due-Diligence)*
