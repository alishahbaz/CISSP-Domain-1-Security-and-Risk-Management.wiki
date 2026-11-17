# Due Care and Due Diligence

> **CISSP Domain 1 — Security and Risk Management**
> Due care and due diligence are foundational legal and ethical concepts that define the standard of conduct expected of organizations and individuals managing security risk. Together they form the primary defense against negligence claims.

---

## The Core Relationship

```mermaid
graph LR
    DC[Due Care\n🛡️ PROACTIVE\nDo the right things\nin the first place] --> DN{Without Both =\nNegligence}
    DD[Due Diligence\n🔍 REACTIVE\nVerify the right things\nare actually happening] --> DN

    DN -->|Failure leads to| LI[Legal Liability\nFines, sanctions\ncivil/criminal action]
    DC --> P[Protection from\nNegligence Claims]
    DD --> P

    style DC fill:#27AE60,color:#fff
    style DD fill:#2980B9,color:#fff
    style DN fill:#E74C3C,color:#fff
    style P fill:#1ABC9C,color:#fff
    style LI fill:#C0392B,color:#fff
```

---

## Due Care

**Definition:** The precautions that a **prudent person** would reasonably take in order to protect others from unreasonable harm.

> 🧭 **The Prudent Person Standard:** Courts ask — *"What would a reasonable, prudent person have done in the same situation?"* This is the benchmark for due care.

### Characteristics

| Characteristic | Description |
|----------------|-------------|
| **Proactive** | Taken before a problem occurs |
| **Preventive** | Designed to stop harm from happening |
| **Policy-driven** | Formalizes the organization's commitment to protection |

### Examples of Due Care

- Developing and publishing an **Information Security Policy**
- Creating an **Acceptable Use Policy (AUP)** for employees
- Implementing **access controls** on sensitive systems
- Providing **security awareness training** to all staff
- Deploying **firewalls, antivirus, and patching** programs
- Establishing **data classification** standards
- Requiring **background checks** for employees in sensitive roles

> 💡 **Due care is the commitment.** Having the right policies, controls, and standards in place demonstrates that the organization took security seriously before something went wrong.

---

## Due Diligence

**Definition:** The steps taken to **follow up on, monitor, enforce, and verify** that due care principles are actually being followed.

> 🔍 **Due diligence is the verification.** It's not enough to have a policy — you must check that people are following it.

### Characteristics

| Characteristic | Description |
|----------------|-------------|
| **Reactive / Ongoing** | Responds to and monitors the due care measures in place |
| **Verification-focused** | Confirms controls are actually working |
| **Evidence-generating** | Creates audit trails showing oversight was exercised |

### Examples of Due Diligence

- Conducting **internal and external audits** against policies
- Running **penetration tests** and **vulnerability assessments**
- **Reviewing access logs** to detect unauthorized activity
- **Enforcing disciplinary actions** when policy violations occur
- Performing **third-party vendor assessments**
- **Following up** on audit findings and remediation items
- Conducting **background check verification** and reference checks

> 💡 **Due diligence is the follow-through.** It's the organization proving that its due care commitments weren't just words on paper.

---

## Proactive vs. Reactive Framework

```mermaid
graph TD
    subgraph DueCare["🛡️ Due Care — PROACTIVE"]
        DC1[Information Security Policy]
        DC2[Acceptable Use Policy]
        DC3[Security Standards]
        DC4[Access Control Implementation]
        DC5[Security Training Programs]
        DC6[Guidelines & Procedures]
    end

    subgraph DueDiligence["🔍 Due Diligence — REACTIVE"]
        DD1[Internal Audits]
        DD2[External Audits]
        DD3[Penetration Testing]
        DD4[Policy Enforcement]
        DD5[Disciplinary Actions]
        DD6[Vendor Assessments]
    end

    DueCare -->|Verified and enforced by| DueDiligence
    DueDiligence -->|Drives improvements to| DueCare

    style DueCare fill:#E8F8F5
    style DueDiligence fill:#EBF5FB
```

---

## Negligence

**Definition:** Failure to exercise the level of care that a reasonable person would exercise in similar circumstances — specifically, failure to demonstrate due care AND/OR due diligence.

### The Negligence Test

Courts typically examine four elements to determine if negligence occurred:

```mermaid
graph TD
    E1[1️⃣ Duty\nDid the defendant have\na duty to protect the plaintiff?] --> E2
    E2[2️⃣ Breach\nDid the defendant fail\nto meet that duty?] --> E3
    E3[3️⃣ Causation\nDid the breach directly\ncause the harm?] --> E4
    E4[4️⃣ Damages\nDid actual, measurable\nharm occur?]

    E4 --> N[NEGLIGENCE ESTABLISHED\nLiability attaches]

    style E1 fill:#3498DB,color:#fff
    style E2 fill:#E67E22,color:#fff
    style E3 fill:#E74C3C,color:#fff
    style E4 fill:#C0392B,color:#fff
    style N fill:#2C3E50,color:#fff
```

### Who Bears the Risk?

> ⚠️ **Negligence is especially critical for senior management and the Board.** They are the ones who can be held personally accountable when the organization fails to demonstrate due care and due diligence.

| Party | Risk if Negligence is Found |
|-------|----------------------------|
| **Board of Directors** | Personal liability, regulatory sanctions, reputational damage |
| **Senior Management** | Termination, personal civil liability, criminal charges |
| **Security Manager** | Professional liability, loss of certification |
| **Organization** | Fines, lawsuits, regulatory action, loss of operating license |

### Scenarios That Create Negligence Exposure

- Known vulnerability left unpatched despite awareness
- No security awareness training provided to employees
- Audit findings ignored without remediation
- No business continuity planning despite identified critical risks
- Data breach from controls that were never tested

---

## The Protection Formula

```mermaid
graph LR
    DC[✅ Due Care\nPolicies, standards,\ncontrols in place] --> PROT
    DD[✅ Due Diligence\nAudits, enforcement,\nverification conducted] --> PROT

    PROT[🛡️ Protection from\nNegligence Claims\nDemonstrated reasonable\ncare and oversight]

    DC2[❌ No Due Care\nNo policies,\nno controls] --> NEG
    DD2[❌ No Due Diligence\nNo audits,\nno enforcement] --> NEG

    NEG[⚠️ Negligence\nLegal liability exposed\nOrganization and leaders\nare at risk]

    style DC fill:#27AE60,color:#fff
    style DD fill:#27AE60,color:#fff
    style PROT fill:#1ABC9C,color:#fff
    style DC2 fill:#E74C3C,color:#fff
    style DD2 fill:#E74C3C,color:#fff
    style NEG fill:#C0392B,color:#fff
```

---

## 🗝️ Key Takeaways

> **The essential distinction:**
> - **Due Care** = Proactive — doing the right things to establish protection (policies, controls, training)
> - **Due Diligence** = Reactive/Ongoing — verifying and enforcing that due care measures work (audits, enforcement)
>
> **Together** they protect the organization and its leaders from negligence claims.
>
> **Without one or both** = negligence exposure = legal liability for the organization, senior management, and the board.
>
> The "prudent person" standard is the legal benchmark — *what would a reasonable, careful person have done?*

---

## 📝 Exam Tips

> 💡 **Tip 1:** **Due Care = Proactive / Preventive.** Due Diligence = **Verification / Enforcement**. This is the most direct exam question on this topic.

> 💡 **Tip 2:** Having a security policy alone is **Due Care** — not enough. You must also audit compliance with it (Due Diligence) to avoid negligence.

> 💡 **Tip 3:** Negligence can arise from either failure: not having controls (no due care) OR having controls but never checking they work (no due diligence).

> 💡 **Tip 4:** Senior management and the board are specifically at risk from negligence claims — they have a fiduciary duty to exercise oversight.

> 💡 **Tip 5:** In scenario questions, if an organization has policies but never audits compliance → they have due care but **lack due diligence** → still exposed to negligence.

> 💡 **Tip 6:** The prudent person standard is objective — it asks what a *reasonable person* would do, not what the best-in-class organization would do.

---

*Previous: [Security Control Frameworks](Security-Control-Frameworks) | Next: [Ethics](Ethics)*
