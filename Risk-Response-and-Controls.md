# Risk Response and Controls

> **CISSP Domain 1 — Security and Risk Management**
> *This page is part of the CISSP Domain 1 Study Guide.*

---

## Table of Contents

1. [Risk Response Options](#risk-response-options)
2. [Risk Treatment Flow](#risk-treatment-flow)
3. [Types of Controls](#types-of-controls)
4. [Control Selection](#control-selection)
5. [Key Risk Formulas](#key-risk-formulas)
6. [Risk Acceptance vs. Risk Tolerance](#risk-acceptance-vs-risk-tolerance)
7. [Key Takeaways](#key-takeaways)
8. [Exam Tips](#exam-tips)

---

## Risk Response Options

Once risks have been identified and assessed, the organization must choose how to **respond** to each one. There are four fundamental response strategies:

```mermaid
graph TD
    RA["📊 Risk Assessment<br/>Complete"]

    RA --> AV["🚫 AVOID<br/>Cease the<br/>risk-laden activity"]
    RA --> MI["🛡️ MITIGATE / REDUCE<br/>Implement controls<br/>to reduce the risk"]
    RA --> TR["🤝 TRANSFER<br/>Share risk with<br/>a third party"]
    RA --> AC["✅ ACCEPT<br/>Acknowledge and<br/>accept the loss<br/>if it occurs"]

    style RA fill:#2980b9,color:#fff,stroke:#1f618d
    style AV fill:#c0392b,color:#fff,stroke:#922b21
    style MI fill:#27ae60,color:#fff,stroke:#1e8449
    style TR fill:#e67e22,color:#fff,stroke:#ca6f1e
    style AC fill:#8e44ad,color:#fff,stroke:#6c3483
```

### Response Options Explained

| Response | Description | When to Use | Real-World Example |
|----------|-------------|-------------|-------------------|
| **Avoid** | Cease the activity that creates the risk entirely | When the risk is too high and the activity is not essential to the business | Closing a branch office in an extremely high-crime area; discontinuing a product with unacceptable liability |
| **Mitigate / Reduce** | Implement controls to lower the likelihood or impact of the risk | When the activity must continue but risk can be reduced to an acceptable level | Installing a firewall; adding MFA; wearing seatbelts |
| **Transfer** | Share the financial consequence of the risk with a third party | When the risk cannot be eliminated and the cost of transfer is less than the potential loss | Purchasing cyber insurance; joint ventures; outsourcing to an MSP with contractual liability |
| **Accept** | Acknowledge the risk exists and absorb the loss if it materializes | When the cost of mitigation exceeds the potential loss, or risk is within tolerance | Lending a small amount of money to a friend; accepting a bug that costs $100 to fix but only causes $5 in damage |

> **Important:** "Accept" is a **deliberate, documented decision** — it is not the same as ignoring a risk. Accepted risks must be formally acknowledged by the **risk owner**.

### A Fifth Option: Risk Rejection / Ignore

| Option | Description |
|--------|-------------|
| **Reject / Ignore** | Pretend the risk doesn't exist — not a legitimate strategy | This is a **failure of risk management**, not a response option. Never present this as a valid answer on the exam. |

---

## Risk Treatment Flow

After selecting a response strategy, the organization implements, verifies, and reports:

```mermaid
flowchart LR
    RAR["📄 Risk Assessment<br/>Report"]
    SR["🎯 Select<br/>Response Strategy<br/>(Avoid/Mitigate/<br/>Transfer/Accept)"]
    IC["⚙️ Implement<br/>Controls"]
    RE["🔍 Reassess<br/>Residual Risk"]
    RM["📊 Report to<br/>Management"]

    RAR --> SR
    SR  --> IC
    IC  --> RE
    RE  --> RM
    RM  -.->|"new cycle"| RAR

    style RAR fill:#2980b9,color:#fff,stroke:#1f618d
    style SR  fill:#e67e22,color:#fff,stroke:#ca6f1e
    style IC  fill:#27ae60,color:#fff,stroke:#1e8449
    style RE  fill:#c0392b,color:#fff,stroke:#922b21
    style RM  fill:#8e44ad,color:#fff,stroke:#6c3483
```

> After implementing controls, a **reassessment** is essential — controls may reduce risk below the acceptance level, or they may be insufficient, requiring additional treatment.

---

## Types of Controls

Security controls are organized across two dimensions: **category** (what type of control is it?) and **function** (when does it act?).

### Control Categories

| Category | Description |
|----------|-------------|
| **Managerial / Administrative** | Policies, procedures, standards, guidelines — governance-based controls |
| **Technical / Logical** | Technology-based controls — software, hardware, cryptography |
| **Physical** | Controls that protect the physical environment and assets |

### Control Functions

| Function | Timing | Purpose |
|----------|--------|---------|
| **Directive** | Proactive (Safeguard) | Establishes rules and expectations — guidance for correct behavior |
| **Deterrent** | Proactive (Safeguard) | Discourages potential attackers before an incident |
| **Preventive** | Proactive (Safeguard) | Blocks or stops attacks from succeeding |
| **Detective** | Reactive (Countermeasure) | Identifies that an incident has occurred or is in progress |
| **Corrective** | Reactive (Countermeasure) | Reduces the impact of an incident after detection |
| **Recovery** | Reactive (Countermeasure) | Restores normal operations after an incident |

### The Control Matrix

```mermaid
graph TB
    subgraph PROACTIVE["🛡️ PROACTIVE — Safeguards (Prevent bad things from happening)"]
        DIR["DIRECTIVE<br/>Sets rules &amp; expectations"]
        DET["DETERRENT<br/>Discourages attackers"]
        PRV["PREVENTIVE<br/>Blocks attacks"]
    end
    subgraph REACTIVE["🚨 REACTIVE — Countermeasures (Respond when bad things happen)"]
        DCT["DETECTIVE<br/>Identifies incidents"]
        COR["CORRECTIVE<br/>Reduces impact"]
        RCV["RECOVERY<br/>Restores operations"]
    end

    style PROACTIVE fill:#e8f5e9,stroke:#27ae60
    style REACTIVE  fill:#fce4e4,stroke:#c0392b
```

### Complete Control Reference Table

| | **Managerial / Administrative** | **Technical / Logical** | **Physical** |
|---|---|---|---|
| **Directive** *(Proactive)* | Security policies, standards, procedures, acceptable use policies | System access banners ("Authorized Users Only"), configuration standards | Warning signs, posted notices, security awareness posters |
| **Deterrent** *(Proactive)* | Disciplinary action policies, HR consequences documentation | Login warning messages, account lockout policies, visible monitoring notices | Security fences, guard booths, visible cameras, security lighting |
| **Preventive** *(Proactive)* | Background checks, separation of duties, mandatory vacation | Passwords, MFA, encryption, access controls, firewalls, code signing | Locks, biometrics, badge readers, mantrap/airlock entries, cable locks |
| **Detective** *(Reactive)* | Audit trails, management reviews, risk assessments, compliance audits | IDS/IPS, log monitoring, SIEM, file integrity monitoring (FIM) | Smoke detectors, CCTV/video surveillance, motion sensors, security patrols |
| **Corrective** *(Reactive)* | Incident response procedures, disciplinary action post-incident | Patches and updates, antivirus remediation, account termination scripts | Fire extinguishers, containment barriers |
| **Recovery** *(Reactive)* | Disaster Recovery Plans (DRP), Business Continuity Plans (BCP), insurance claims | Backups, system snapshots, failover clusters, data replication | Physical facility rebuilding, replacement hardware procurement |

> **Memory Aid:** Think of it as a grid — **when** does the control act (rows) × **what type** is it (columns). A single security measure can appear in multiple cells (e.g., encryption is both Preventive and Technical).

---

## Control Selection

Controls are not selected arbitrarily. The selection process involves multiple factors:

### Selection Criteria

```mermaid
graph TD
    NR["📋 Is the control<br/>REQUIRED?<br/>(legislation, regulation,<br/>contract mandate)"]
    RC["✅ REQUIRED<br/>Must be implemented<br/>regardless of cost"]
    RM["📊 RECOMMENDED<br/>(audit findings,<br/>risk assessment)"]
    AV["🔧 Available Controls<br/>Interoperability<br/>Technology maturity<br/>Vendor support"]
    CB["💰 Cost-Benefit Analysis<br/>Purchase price<br/>+ Maintenance<br/>+ Training<br/>+ Performance impact<br/>vs. Risk reduction value"]
    MG["👔 Management Decision<br/>Final selection authority<br/>(they fund it, they decide)"]

    NR -->|"Yes"| RC
    NR -->|"No"| RM
    RM --> AV
    AV --> CB
    CB --> MG

    style RC fill:#c0392b,color:#fff,stroke:#922b21
    style MG fill:#2980b9,color:#fff,stroke:#1f618d
```

### Cost-Benefit Analysis — Full Cost Considerations

When evaluating a control, the purchase price is only the beginning:

| Cost Component | Examples |
|----------------|----------|
| **Acquisition cost** | Software license, hardware purchase |
| **Implementation cost** | Installation, configuration, integration work |
| **Maintenance cost** | Ongoing updates, vendor support contracts |
| **Training cost** | Staff training time, productivity loss during learning curve |
| **Performance impact** | Encryption overhead, added latency, processing load |
| **Operational burden** | Help desk load increase, false positive management |

> **Rule of thumb:** A control should cost **less** than the risk it mitigates. If annual control cost > ALE (Annual Loss Expectancy), the control may not be economically justified — unless required by law or regulation.

> **Management has final authority** over control selection — the security team recommends, but management decides. They bear responsibility for the budget and the residual risk.

---

## Key Risk Formulas

> ### 📐 Risk Formulas — Highly Testable
>
> ```
> ┌─────────────────────────────────────────────────────────────────┐
> │                                                                 │
> │   Inherent Risk  = Total risk BEFORE any controls are applied  │
> │                                                                 │
> │   Residual Risk  = Total Risk − Control Effectiveness           │
> │                                                                 │
> │   Risk Acceptance = The level of risk the owner will tolerate  │
> │                                                                 │
> │   ✅ GOAL: Residual Risk ≤ Risk Acceptance Level               │
> │                                                                 │
> └─────────────────────────────────────────────────────────────────┘
> ```

### Quantitative Risk Formulas

| Formula | Calculation |
|---------|------------|
| **SLE** (Single Loss Expectancy) | Asset Value (AV) × Exposure Factor (EF) |
| **ALE** (Annual Loss Expectancy) | SLE × Annual Rate of Occurrence (ARO) |
| **Control Value** | ALE *before* control − ALE *after* control − Annual Cost of Control |

---

## Risk Acceptance vs. Risk Tolerance

These terms are related but distinct — and frequently confused on the exam:

```mermaid
graph LR
    IR["⚠️ Inherent Risk<br/>(Total risk before controls)"]
    CT["⚙️ Apply Controls<br/>(Mitigate)"]
    RR["📊 Residual Risk<br/>(Risk after controls)"]
    RAL["📏 Risk Acceptance<br/>Level<br/>(Owner's maximum)"]
    RT["📐 Risk Tolerance<br/>(Acceptable deviation<br/>from acceptance level)"]

    IR -->|"reduced by"| CT
    CT -->|"results in"| RR
    RR -->|"compared to"| RAL
    RAL -->|"buffered by"| RT

    style IR  fill:#c0392b,color:#fff,stroke:#922b21
    style CT  fill:#e67e22,color:#fff,stroke:#ca6f1e
    style RR  fill:#f39c12,color:#fff,stroke:#d68910
    style RAL fill:#27ae60,color:#fff,stroke:#1e8449
    style RT  fill:#2980b9,color:#fff,stroke:#1f618d
```

### Definitions and Examples

| Concept | Definition | Example |
|---------|------------|---------|
| **Risk Acceptance Level** | The maximum level of residual risk the risk owner will accept | Risk owner says: "I'll accept up to $10,000 in annual loss" |
| **Residual Risk** | The actual remaining risk after controls are applied | After controls: measured at $5,000 ✅ (acceptable) OR $11,000 ❌ (exceeds limit) |
| **Risk Tolerance** | The willingness to deviate from the acceptance level when further reduction is cost-prohibitive | Owner says: "I'll tolerate up to $12,000 if reducing below $10K would cost $50K in controls" |

### Decision Scenarios

```
Scenario A — Residual Risk BELOW Acceptance Level:
   Residual Risk = $5,000 | Acceptance = $10,000 → ✅ ACCEPTED — goal achieved

Scenario B — Residual Risk ABOVE Acceptance Level:
   Residual Risk = $11,000 | Acceptance = $10,000 → ❌ MORE CONTROLS NEEDED
   ... or invoke Risk Tolerance if cost-prohibitive to reduce further

Scenario C — Risk Tolerance Applied:
   Residual Risk = $11,000 | Acceptance = $10,000 | Tolerance = $2,000 buffer
   $11,000 ≤ $10,000 + $2,000 = $12,000 → ✅ TOLERATED — documented exception
```

> **Only the Risk Owner** can determine what is acceptable. The security team advises — the risk owner decides.

---

## Key Takeaways

> ### 📌 Core Concepts to Remember
>
> 1. **Four risk responses: Avoid, Mitigate, Transfer, Accept** — "Ignore" is not a valid option
> 2. **Acceptance is a deliberate decision** — it must be documented and owned by the risk owner
> 3. **Controls have three categories**: Managerial, Technical, Physical
> 4. **Controls have six functions**: Directive, Deterrent, Preventive, Detective, Corrective, Recovery
> 5. **Proactive controls = Safeguards** (prevent); **Reactive controls = Countermeasures** (respond)
> 6. **Inherent Risk** is before controls; **Residual Risk** is after controls
> 7. **Goal**: Residual Risk ≤ Risk Acceptance Level
> 8. **Management makes the final control selection** — security teams recommend
> 9. **Cost-benefit includes more than purchase price** — maintenance, training, and performance impact count

---

## Exam Tips

> ### 🎯 CISSP Exam Tips — Risk Response and Controls
>
> - **"Reject/Ignore" is never a valid risk response** — if you see it listed, eliminate it
> - Know all **six control functions** and be able to classify examples (e.g., "a fence is a physical deterrent control")
> - The **3×6 control matrix** (Managerial/Technical/Physical × Directive/Deterrent/Preventive/Detective/Corrective/Recovery) — expect classification questions
> - **Inherent Risk vs. Residual Risk** — Inherent is BEFORE controls; Residual is AFTER
> - **ALE = SLE × ARO** — always memorize this for quantitative questions
> - A **required control** (legal/regulatory mandate) is implemented regardless of cost-benefit
> - **Management decides** which controls to implement — not the security team, not the auditor
> - **Risk Tolerance** is the buffer around Risk Acceptance — having tolerance does not mean abandoning the acceptance level; it means allowing a documented, temporary, or cost-justified deviation

---

## Navigation

⬅️ **Previous:** [Threat Modeling and Risk Assessment](Threat-Modeling-and-Risk-Assessment) &nbsp;|&nbsp; ➡️ **Next:** [Risk Monitoring and Reporting](Risk-Monitoring-and-Reporting)

---

*CISSP Domain 1 Study Guide — Security and Risk Management*
