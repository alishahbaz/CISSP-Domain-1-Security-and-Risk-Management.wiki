# Threat Modeling and Risk Assessment

> **CISSP Domain 1 — Security and Risk Management**
> *This page is part of the CISSP Domain 1 Study Guide.*

---

## Table of Contents

1. [Risk Assessment Overview](#risk-assessment-overview)
2. [Risk Identification Sources](#risk-identification-sources)
3. [Assessment Depth](#assessment-depth)
4. [Threat Modeling](#threat-modeling)
5. [Threat Components](#threat-components)
6. [Threat Actors](#threat-actors)
7. [Threat Actor Analysis](#threat-actor-analysis)
8. [The Attack Surface](#the-attack-surface)
9. [Risk Analysis Methods](#risk-analysis-methods)
10. [NIST Risk Determination](#nist-risk-determination)
11. [Risk Assessment Report](#risk-assessment-report)
12. [Risk Register](#risk-register)
13. [Key Takeaways](#key-takeaways)
14. [Exam Tips](#exam-tips)

---

## Risk Assessment Overview

A risk assessment is the structured process of identifying and analyzing what can go wrong, how likely it is, and what the impact would be. It answers three fundamental questions:

1. **What are we protecting?** (assets)
2. **Who or what is the enemy?** (threats)
3. **How bad could it be?** (impact)

```mermaid
flowchart LR
    ID["🔎 IDENTIFY<br/>Know what you're<br/>protecting AND<br/>who the enemy is"]
    AS["📊 ASSESS / ANALYZE<br/>Analyze threats and<br/>vulnerabilities against<br/>assets — likelihood &amp; impact"]
    RP["📄 REPORT<br/>Generate risk<br/>assessment report<br/>with prioritized findings"]

    ID -->|" "| AS
    AS -->|" "| RP
    RP -.->|"feeds next cycle"| ID

    style ID fill:#2980b9,color:#fff,stroke:#1f618d
    style AS fill:#e67e22,color:#fff,stroke:#ca6f1e
    style RP fill:#27ae60,color:#fff,stroke:#1e8449
```

| Phase | Key Activity |
|-------|-------------|
| **Identify** | Inventory assets; identify threats, threat actors, and vulnerabilities |
| **Assess / Analyze** | Determine likelihood and impact of each threat scenario |
| **Report** | Document findings, prioritize risks, and recommend responses |

---

## Risk Identification Sources

Risk identification is not guesswork — it draws on multiple structured information sources:

| Source | What It Provides |
|--------|-----------------|
| **Historical context** | Past incidents and near-misses within the organization |
| **Industry sector analysis** | Threats common to your industry (finance, healthcare, utilities) |
| **Current trouble reports / help desk** | Patterns indicating active vulnerabilities or attacker probing |
| **Audits** | Compliance gaps and control weaknesses |
| **Penetration testing** | Demonstrated exploitable vulnerabilities |
| **Vulnerability assessments** | Known unpatched weaknesses in systems |
| **Management direction** | Business changes that introduce new risk areas |

### Where to Focus Identification Efforts

Not all systems warrant the same depth of scrutiny. Prioritize:

- 🔴 **High-risk areas** — systems that hold the most sensitive or valuable data
- 💰 **Financial systems** — high fraud and integrity risk
- 🔄 **Areas of recent change** — new deployments, reorganizations, process changes
- ⚠️ **Systems with known incidents** — history predicts future risk

---

## Assessment Depth

The depth of analysis applied should be proportional to the risk level and state of the system:

| Approach | When to Use | What It Involves |
|----------|-------------|-----------------|
| **Cursory overview** | Stable, unchanged, low-risk systems | High-level review; confirm no new exposures |
| **In-depth analysis** | New deployments, problematic areas, recent incidents | Root cause analysis; detailed threat and vulnerability mapping |

> **Root cause analysis** is essential for in-depth assessments — understanding *why* a vulnerability exists (not just *that* it exists) allows the organization to address systemic weaknesses rather than symptoms.

---

## Threat Modeling

**Threat modeling** is the process of systematically identifying threats specific to **your** operational environment, assets, and architecture. It is not a generic exercise — the relevant threats differ dramatically by:

- Industry sector (healthcare vs. defense vs. retail)
- Technology stack (cloud-native vs. legacy on-premises)
- Geographic presence (domestic vs. multinational)
- Regulatory environment (HIPAA, PCI-DSS, FedRAMP)

> **Key Insight:** A small retail company and a national intelligence agency may use the same software, but they face entirely different threat landscapes. Threat modeling must be customized to context.

### Common Threat Modeling Methodologies

| Methodology | Focus |
|-------------|-------|
| **STRIDE** | Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege |
| **PASTA** | Process for Attack Simulation and Threat Analysis — business-risk focused |
| **DREAD** | Damage, Reproducibility, Exploitability, Affected users, Discoverability — scoring model |
| **VAST** | Visual, Agile, and Simple Threat modeling — DevOps/Agile environments |

---

## Threat Components

Every threat scenario can be decomposed into three interconnected elements:

```mermaid
graph LR
    TA["👤 THREAT ACTOR<br/><i>Who or what is<br/>the source?</i>"]
    TE["⚡ THREAT EVENT<br/><i>What action are<br/>they taking?</i>"]
    VU["🔓 VULNERABILITY<br/><i>What weakness does<br/>the action exploit?</i>"]
    IM["💥 IMPACT<br/><i>What harm is done<br/>to the asset?</i>"]
    AS["💎 ASSET<br/><i>What is being<br/>targeted?</i>"]

    TA -->|"initiates"| TE
    TE -->|"exploits"| VU
    VU -->|"causes harm to"| AS
    AS -->|"suffers"| IM

    style TA fill:#c0392b,color:#fff,stroke:#922b21
    style TE fill:#e67e22,color:#fff,stroke:#ca6f1e
    style VU fill:#f39c12,color:#fff,stroke:#d68910
    style AS fill:#27ae60,color:#fff,stroke:#1e8449
    style IM fill:#8e44ad,color:#fff,stroke:#6c3483
```

> **Formula:** Threat Actor + Threat Event → exploits → Vulnerability → causes → Impact to Asset

---

## Threat Actors

NIST SP 800-30 classifies threat sources into categories based on origin and intent:

| Category | Type | Examples |
|----------|------|----------|
| **Adversarial (Intentional)** | Human — deliberate | Individuals, organized crime, nation states, competitors, Advanced Persistent Threats (APTs), disgruntled insiders |
| **Accidental (Human)** | Human — unintentional | Users accidentally deleting files, administrators applying wrong configurations, misrouted emails |
| **Structural** | System/equipment failure | Aging hardware failure, environmental controls (high humidity/temperature), software bugs and memory corruption |
| **Environmental — Natural** | Acts of nature | Storms, earthquakes, floods, hurricanes, volcanic eruptions, wildfires |
| **Environmental — Man-made** | Human-caused indirect | Rail car derailments near facilities, chemical spills, industrial accidents affecting infrastructure |
| **Environmental — Unusual** | Space/geophysical | Solar flares, geomagnetic storms, sunspot activity affecting electronics |
| **Infrastructure** | Utility/service failure | Telecommunications outages, power grid failures, ISP disruptions |

> **💡 Note:** Many organizations focus heavily on adversarial threats and overlook **structural** and **environmental** threats. A flooded data center or a failed disk array can be just as damaging as a hacker.

---

## Threat Actor Analysis

Understanding your adversary is as important as understanding your vulnerabilities. Analyze threat actors across four dimensions:

### Motivation

| Motivation | Actor Profile |
|------------|--------------|
| **Financial gain** | Organized crime, ransomware operators, fraudsters |
| **Ego / notoriety** | Script kiddies, some hacktivists |
| **Hacktivism** | Ideologically motivated groups (Anonymous, etc.) |
| **Espionage** | Nation states, corporate intelligence actors |
| **Destruction** | Nation states targeting critical infrastructure |

### Capabilities

```
Script Kiddie ←————————————————————————→ Advanced Persistent Threat (APT)
   Uses existing       Moderate skills      Custom tools, zero-days,
   tools/scripts       and knowledge        nation-state resources
   Low sophistication                       Extreme sophistication
```

### Persistence

| Actor Type | Persistence Level | Implication |
|------------|-----------------|-------------|
| **Opportunistic** | Low — move on when blocked | Basic controls often sufficient deterrent |
| **Financially motivated** | Medium — will retry different vectors | Layered defenses needed |
| **APT / Nation state** | Very high — paid to persist until goal achieved | Assume breach; focus on detection and response |

> **Key Insight:** **Risk management = prevent + detect + respond.** Against persistent adversaries, prevention alone is insufficient. Detection and response capabilities become critical.

---

## The Attack Surface

The **attack surface** is the total set of different points where an attacker could try to enter or extract data from an environment. Assessing it requires both **creativity** and **methodical analysis**.

### Attack Vectors

| Vector | Examples |
|--------|----------|
| **Network** | Open ports, unpatched services, weak protocols, VPN misconfigurations |
| **Customer / User Input** | SQL injection, XSS, buffer overflow via web forms |
| **Hardware** | Side-channel attacks (Meltdown/Spectre), firmware tampering, rogue devices |
| **Social Engineering** | Phishing, vishing, pretexting, business email compromise (BEC) |
| **Physical Access** | Tailgating, dumpster diving, unattended terminals |
| **Supply Chain** | Compromised software updates, counterfeit hardware, malicious code in dependencies |

### Attack Surface Measurement

- **Relative Attack Surface Quotient (RASQ):** A metric for quantifying and tracking attack surface size over time — reductions in RASQ indicate improved security posture

### Attack Surface Validation Tools

| Tool | Purpose |
|------|---------|
| **Penetration testing** | Actively validate exploitability of identified attack vectors |
| **Log analysis** | Identify attacker reconnaissance and probing activity |
| **SIEM** | Correlate events across systems to detect attack patterns |
| **Honeypots / honeynets** | Decoy systems that capture attacker techniques and tools in real time |

> **Honeypots** serve two purposes: they **detect** attacker activity and they **educate** defenders about real attacker behavior and tooling — invaluable for improving defenses.

---

## Risk Analysis Methods

Three approaches exist for analyzing and quantifying risk. Most organizations use a combination.

| Method | Basis | Pros | Cons |
|--------|-------|------|------|
| **Quantitative** | Financial/monetary values (dollar amounts) | Precise dollar figures support cost-benefit analysis; easy to justify budget | Complex to calculate; ALE estimates may have wide error margins; can overemphasize financial value at expense of non-monetary impacts |
| **Qualitative** | Descriptive scenarios and ordinal levels (Very Low / Low / Medium / High / Very High) | Easy for non-technical stakeholders to understand; faster to produce | No dollar values; harder to prioritize competing risks objectively |
| **Semi-Quantitative** | Combines financial figures with scenario-based analysis | Best of both worlds — numerical precision with narrative context | More effort than either method alone |

### Quantitative Risk Terms

| Term | Formula / Definition |
|------|---------------------|
| **Asset Value (AV)** | Dollar value of the asset |
| **Exposure Factor (EF)** | Percentage of asset value lost if threat occurs |
| **Single Loss Expectancy (SLE)** | AV × EF — loss from one incident |
| **Annual Rate of Occurrence (ARO)** | Expected number of incidents per year |
| **Annual Loss Expectancy (ALE)** | SLE × ARO — expected annual loss |

---

## NIST Risk Determination

NIST SP 800-30 R1 provides a structured approach for determining overall risk level using two key factors:

### Likelihood Scale

| Level | Description |
|-------|-------------|
| **Very High** | Nearly certain; multiple times per day or week |
| **High** | Highly likely; occurs several times per year |
| **Moderate** | Likely; occurs at least once per year |
| **Low** | Unlikely; occurs once in a few years |
| **Very Low** | Rare; occurs less than once in 10 years |

### Impact Scale

| Level | Description |
|-------|-------------|
| **Very High** | Catastrophic — complete shutdown of mission-critical operations |
| **High** | Severe — major degradation; significant financial/reputational damage |
| **Moderate** | Significant — noticeable degradation; moderate loss |
| **Low** | Minor — limited degradation; minor loss |
| **Very Low / Negligible** | Minimal — no significant effect on operations |

### Risk Matrix (Heat Map)

The combination of Likelihood × Impact produces the overall risk level:

| | **Very Low Impact** | **Low Impact** | **Moderate Impact** | **High Impact** | **Very High Impact** |
|---|:---:|:---:|:---:|:---:|:---:|
| **Very High Likelihood** | 🟡 M | 🟠 H | 🔴 VH | 🔴 VH | 🔴 VH |
| **High Likelihood** | 🟢 L | 🟡 M | 🟠 H | 🔴 VH | 🔴 VH |
| **Moderate Likelihood** | 🟢 L | 🟡 M | 🟡 M | 🟠 H | 🔴 VH |
| **Low Likelihood** | 🟣 VL | 🟢 L | 🟡 M | 🟡 M | 🟠 H |
| **Very Low Likelihood** | 🟣 VL | 🟣 VL | 🟢 L | 🟢 L | 🟡 M |

**Legend:** 🟣 VL = Very Low &nbsp;|&nbsp; 🟢 L = Low &nbsp;|&nbsp; 🟡 M = Medium &nbsp;|&nbsp; 🟠 H = High &nbsp;|&nbsp; 🔴 VH = Very High

> **Reading the matrix:** A threat with **Very High Likelihood** but only **Very Low Impact** yields a **Medium** overall risk — likelihood alone does not determine risk level. Both dimensions matter equally.

---

## Risk Assessment Report

The risk assessment report is the primary deliverable of the assessment phase. It must be:

- **Comprehensive** — lists all identified risks with their associated severity level
- **Prioritized** — ranks risks to help management allocate resources effectively
- **Actionable** — includes specific recommendations for treatment
- **Fair** — credits controls already in development (don't penalize for work in progress)
- **Time-bound** — reflects the state of the environment at a specific point in time

### Typical Report Structure

```
1. Executive Summary
2. Scope and Methodology
3. Risk Findings (ranked by severity)
   ├── Risk ID and description
   ├── Threat actor / threat event
   ├── Affected assets
   ├── Current controls in place
   ├── Likelihood and impact rating
   ├── Overall risk level
   └── Recommended response
4. Controls Already in Development (credit given)
5. Conclusions and Next Steps
```

---

## Risk Register

The **risk register** is the organization's central repository for all known risks. It is a living document that evolves as risks are identified, treated, or retired.

```mermaid
graph LR
    PT["🔍 Pen Tests"]          --> RR["📋 RISK REGISTER<br/>Central Repository<br/>for All Known Risks"]
    AU["📑 Audit Reports"]      --> RR
    IN["⚠️ Incidents"]          --> RR
    RA["📊 Risk Assessments"]   --> RR
    RR --> MV["👔 Management<br/>Visibility"]
    RR --> PR["📈 Risk Prioritization<br/>&amp; Treatment Tracking"]

    style RR fill:#2980b9,color:#fff,stroke:#1f618d
    style MV fill:#27ae60,color:#fff,stroke:#1e8449
    style PR fill:#8e44ad,color:#fff,stroke:#6c3483
```

### Risk Register Fields

| Field | Description |
|-------|-------------|
| **Risk ID** | Unique identifier for tracking and referencing |
| **Risk Description** | Clear statement of the risk scenario |
| **Source** | Origin of identification (pen test, audit, incident, assessment) |
| **Severity / Level** | VL / L / M / H / VH rating |
| **Risk Owner** | Person accountable for treatment decisions |
| **Current Controls** | Existing mitigations already in place |
| **Recommended Response** | Avoid / Mitigate / Transfer / Accept |
| **Target Resolution Date** | Deadline for treatment |
| **Milestones** | Intermediate checkpoints toward resolution |
| **Current Status** | Open / In Progress / Accepted / Closed |

> The risk register provides **management visibility** into the organization's current risk posture and is the foundation for risk reporting and governance.

---

## Key Takeaways

> ### 📌 Core Concepts to Remember
>
> 1. **Risk assessment = Identify → Assess → Report** — a cycle that feeds back into itself
> 2. **Threat modeling is context-specific** — the threats facing your organization depend on your industry, technology, and geography
> 3. **Threat actors have different motivations and persistence levels** — APTs will not give up; opportunistic attackers will
> 4. **The risk matrix requires BOTH likelihood AND impact** — high likelihood + low impact may only be medium risk
> 5. **Qualitative, quantitative, and semi-quantitative methods** each have appropriate use cases — know when to apply each
> 6. **The risk register is the master record** — feeds from pen tests, audits, incidents, and assessments
> 7. **NIST 800-30** is the primary standard for risk assessments — know its likelihood and impact scales

---

## Exam Tips

> ### 🎯 CISSP Exam Tips — Threat Modeling and Risk Assessment
>
> - Know the **three categories of risk analysis**: quantitative (dollar values), qualitative (descriptive levels), semi-quantitative (combined)
> - **ALE = SLE × ARO** is a testable quantitative formula — know all the components
> - The **NIST 5×5 risk matrix** is frequently referenced — understand that both likelihood AND impact determine risk level
> - **Threat actors include accidental and environmental** sources — not only malicious humans
> - **APTs are persistent** — once they have a foothold, they do not leave without active incident response
> - **STRIDE, PASTA, DREAD** are named threat modeling frameworks — know at least STRIDE for the exam
> - The risk assessment report should **credit controls already in development** — do not penalize in-progress work
> - The **risk register** is updated continuously, not just after formal assessments

---

## Navigation

⬅️ **Previous:** [Risk Management Overview](Risk-Management-Overview) &nbsp;|&nbsp; ➡️ **Next:** [Risk Response and Controls](Risk-Response-and-Controls)

---

*CISSP Domain 1 Study Guide — Security and Risk Management*
