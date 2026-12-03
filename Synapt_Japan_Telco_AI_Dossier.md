# SYNAPT × JAPAN
## Telco & AI Market Dossier: Where Synapt Fits in Japan's AI-Native Society

**Prepared by:** Prodapt, Japan Region Sales Analysis
**Date:** 3 December 2026
**Classification:** Internal, sales-strategy use. Verify figures before external use.

---

## 0. The One-Page Story

Japan's three national carriers have each declared the same thing in 2026: the network is becoming an AI platform. NTT DOCOMO has put an agentic AI system into live maintenance operations. KDDI has committed to a three-year "Power-to-Connect 2028" plan built around an "AI-native society." SoftBank is repositioning itself as an AI infrastructure provider and has built a telecom-specific foundation model. Rakuten Mobile is pushing toward autonomous, self-healing networks.

Every one of them is now building agents. Almost none of them have solved the trust problem that comes with agents: **which knowledge did the agent use, is it current, and can an auditor see why it acted?**

That is Synapt's territory. Synapt turns tickets, manuals, SOPs, source code and database records into a governed knowledge graph. Every answer comes with its passages, its confidence, its risk signals and a traceable reasoning path. Synapt already ships a Telecom workspace, a telecom knowledge pack, ticket-mined episodic memory, and an Agent Connector that governs which external AI agents may query which knowledge.

**The pitch in one line:**
> *Japan's telcos are building agents that act on networks. Synapt gives those agents a memory they can be audited against.*

**Recommended entry packages (detailed in Section 5):**
1. **Synapt Fault Memory**: the grounded knowledge layer behind AI fault-recovery agents (lead with NTT DOCOMO and KDDI).
2. **Synapt Evidence Layer**: explainability and provenance for autonomous network decisions (lead with Rakuten Mobile and SoftBank).
3. **Synapt Sovereign Knowledge Kit**: an on-premises or private-cloud deployment pairing Synapt with domestic LLMs such as tsuzumi 2, PLaMo and Sarashina (lead with the model makers and SIers).
4. **Synapt Agent Gateway**: governed, identity-aware access for multi-vendor agent collaboration (lead with SoftBank, given its work with Samsung on agent-to-agent operations).
5. **Synapt Japanese Operations Studio**: a Japanese-language, 西暦/和暦-aware, locked-down console for enterprise and government buyers (cross-cutting, supports all deals).

---

## 1. The Japan Weather Map (December 2026)

### 1.1 Policy climate: promotion, not prohibition

Japan has chosen a light-touch path. The AI Promotion Act was passed in May 2025 and is described as a "fundamental law" that sets policy direction without detailed compliance obligations or penalties. The first AI Basic Plan was adopted by the Cabinet on 23 December 2025, and a second plan was adopted in July 2026 with a shift toward organisational change in how decisions are made and work is organised.

**What this means for Synapt:** There is no regulatory stick forcing adoption. Buyers adopt because they want speed and competitiveness. The sales pitch therefore has to be about *operational advantage and accountability*, not compliance fear. The AI Guidelines for Business (Ver. 1.2, March 2026) give procurement teams a vocabulary to reference when they ask vendors for transparency.

### 1.2 Money in motion

- The government's second Basic Plan prioritises vertical AI, AI for Science and deployment capability across enterprises and SMEs.
- Prime Minister Sanae Takaichi's strategic sector agenda, as reported by Asia Times, projects 10.5 trillion yen in public and private investment in physical AI by 2040.
- A domestic "sovereign AI" push is visible in the government's selection of domestic LLMs for government AI use. Digital Agency selected tsuzumi 2 and PLaMo 2.0 among others, per a March 2026 Impress Watch reference.

*Unverified:* a secondary aggregator cites a METI budget of ¥1.23 trillion for sovereign AI. Confirm against METI primary sources before quoting.

### 1.3 The sovereignty theme

Across the market, one word keeps returning: **sovereign**. Japanese buyers want models trained on trusted domestic data, hosted in-country, and governed under their own rules. NTT stresses that tsuzumi 2 was built from scratch rather than on another company's base model, citing copyright and provenance concerns. Preferred Networks markets a Japanese-optimised model that avoids translating Japanese prompts into English. Fujitsu, NEC and Hitachi each frame their Anthropic partnerships around "Japanese-style AI" built on security, critical infrastructure and reliability.

**Implication:** Synapt must be positioned as *model-agnostic and deployable inside the sovereign boundary.* It should not compete with the domestic LLMs. It should make them trustworthy and governable.

---

## 2. Company Dossiers

### 2.1 NTT DOCOMO: the autonomous-network pioneer

**Latest moves (2026)**
- **Agentic AI in live operations.** The platform went live across mobile network services on 4 February 2026. It analyses behaviour, troubleshoots and recommends remediation, drawing on data from more than one million network devices. Several AI agents are orchestrated over a graph-modelled network topology. The stack runs on Amazon Bedrock AgentCore with time-series, tabular and graph databases.
- **Commercial 5G core on AWS** with NEC, built using AI-automated network construction (March 2026).
- **AI on vRAN CPUs** (February 2026): AI workloads run alongside vRAN processing on general-purpose servers, lowering the cost of edge AI.
- **Low-latency AI video analytics** with NTT over IOWN APN, using remote GPUs controlled from the 5G core (March 2026).
- **AI-driven network control for 6G** with VIAVI, and autonomous roaming resolution with StarHub and ServiceNow (March 2026).
- **Network slice feasibility prediction**, a joint NTT/DOCOMO demonstration (March 2026).
- **User-level AI-RAN validation with Samsung** (August 2026).
- **Cold-start prediction research.** The "Dual-view Adaptive Retrieval-augmented Tweedie model" was accepted at ACM RecSys 2026 (28 September 2026). It makes accurate predictions from limited history, which matters when new services launch.

**Innovation signal:** DOCOMO is not experimenting. It is running agentic AI on a million-device estate and publishing the architecture. Its research arm is also treating *retrieval-augmented* methods as a core technique. That is a direct opening for a retrieval-and-provenance product.

**Pain points we can reasonably infer**
- Maintenance knowledge sits in engineer heads, old tickets and manuals written in Japanese, and vendor documentation in English.
- Agents that recommend remediation need a defensible reason to be trusted by night-shift operators.
- The AWS-centred stack creates a question about where sensitive operational knowledge should live.

**Synapt angle:** *Synapt Fault Memory.* Synapt ingests historical trouble tickets, alarm runbooks, SOPs and vendor manuals, mines recurring failure patterns as episodic memory, and serves them to DOCOMO's agents through the Agent Connector. Each recommendation carries its source passages and a Retrieval Pass Card score. Operators can see *why* the agent suggested a fix.

**Competitive note:** NTT Group owns tsuzumi. DOCOMO is a sibling of the tsuzumi team, so the pitch must be that Synapt is complementary: it can sit above tsuzumi as the governance and retrieval layer, or sit above any model.

---

### 2.2 NTT Group (tsuzumi): the sovereign-model giant

**Latest moves**
- **tsuzumi 2** launched 20 October 2025. It was built from scratch and is positioned as lightweight, high-performance Japanese LLM that runs on a single GPU, aimed at sensitive workloads on-premises or in private cloud.
- **tsuzumi 2 Vision** (19 May 2026) reads charts, graphs and diagrams in Japanese business documents, still on one GPU.
- **Fine-tuning from manuals** (announced 12 November 2026, to be shown at NTT R&D Forum 18–25 November 2026). A method in which the LLM generates its own varied training material from a company's operating manuals, so a company-specific tsuzumi can be built from far less data. NTT says it will roll this out across NTT Group companies.
- **Cross-LLM vocabulary bridging** (April 2026): heterogeneous LLMs can now collaborate.
- The **AI Constellation** concept: tsuzumi as a specialised node in a multi-agent, debate-style system.

**Innovation signal:** NTT is solving the *knowledge-injection* problem that Synapt solves with a different technique. Its manual-to-training-data method and Synapt's manual-to-graph method attack the same pain from different sides. That is a partnership conversation, not a fight.

**Synapt angle:** *Synapt Sovereign Knowledge Kit.* Synapt is the document-to-knowledge pipeline and governance layer. Where NTT tunes the model, Synapt grounds the answers and proves them. Position Synapt as the "Explainability and Provenance" partner for tsuzumi deployments in regulated sectors (finance, government, healthcare), which NTT already targets.

**Approach:** Start with NTT Communications and NTT DATA (the SI arm) rather than the research lab. NTT DATA is also in the xIPF Consortium (see 2.9).

---

### 2.3 KDDI: infrastructure plus enterprise AI

**Latest moves**
- **Power-to-Connect 2028** (announced May 2026, covering FY2026–FY2028). The strategy is built on an "AI-native society" in which AI is embedded in everyday life, and it targets "AI workforce" services for enterprises and "AI lifestyle" for consumers. KDDI plans ¥1 trillion of growth investment over three years, including physical AI, cloud and applications.
- **Multi-AI base-station optimisation** (February 2026, with KDDI Research). Multiple AI agents run distributed reinforcement learning on individual base stations. KDDI reports a 25% improvement in congested locations and a reduction of more than 95% in parameter-setting work. Rollout across Japan is planned in FY2026 under the "AI for Network" programme.
- **Fault-recovery support AI agent** (commercial from February 2026). It analyses service correlations, equipment alarms and maintenance work to find fault causes. It builds on the "Smart Operation" initiative running since 2021, which centralises fault, performance and quality data.
- **AI data centres.** A ¥100bn investment in a large AI data centre in Osaka. KDDI reports that AI inference accounted for 60% of new orders at its connectivity data centres in April–September 2026, and it describes an "AI Factory Model" at its Osaka Sakai site.
- **Physical AI.** Plans to launch humanoid robots in convenience stores in autumn 2026.
- **Generative AI for network efficiency** using Azure OpenAI.
- **ELYZA** is a KDDI subsidiary that fine-tunes Japanese LLMs.

**Innovation signal:** KDDI has the most explicit *operational-data-first* story in the market. Smart Operation and the 2022 outage lessons show a company that learned the cost of poor fault isolation. The fault-recovery agent is the proof point.

**Pain points we can reasonably infer**
- Fault isolation gets harder as networks virtualise. The agent must reason across services, alarms and maintenance logs, and the reasoning has to be reviewable after an outage.
- KDDI's enterprise AI ambitions depend on packaging knowledge for customers, which requires per-tenant isolation and access control.

**Synapt angle:** *Synapt Fault Memory* (shared with DOCOMO) plus a second, enterprise-facing package. Position Synapt as the **"AI workforce knowledge layer"** that KDDI can resell to enterprise customers, with per-provider isolation, role-based access and audit logs already built in. Synapt's Context Provider model (one isolated knowledge base per team or customer) maps directly onto a multi-tenant enterprise offer.

---

### 2.4 SoftBank Corp.: the AI infrastructure challenger

**Latest moves**
- **Large Telecom Model (LTM).** A telecom-specific generative AI foundation model. In March 2026 it achieved a top-tier overall ranking in the GSMA Open-Telco LLM Benchmarks, which test telecom specification comprehension, domain Q&A, operational log interpretation, telecom mathematics and configuration description.
- **Multi-AI agent platform inside LTM** (March 2026). Multiple agents coordinate across analysis, decision-making and execution, aimed at autonomous operations.
- **Telco AI Cloud vision** (MWC 2026). SoftBank says it is becoming an AI infrastructure provider, with the network as an "active computation platform."
- **AITRAS Orchestrator** open-sourced (February 2026), with its Dynamic Scoring Framework, and integration with Ericsson's SMO and Nokia's AI platform.
- **Industrial edge AI with Mitsubishi Heavy Industries** (March 2026), bringing secure AI inference to factory floors.
- **Sarashina LLM** on Oracle Alloy Cloud PF Type A from June 2026, with rollout to Western Japan data centres from October 2026.
- **Autonomous network with Samsung** (October 2026). Operator and vendor AI agents exchange network conditions and evaluation results over A2A, A2A-T and TMF921, and this work was shown at SVFW 2026. LTM will feature at MWC27.
- **SB Neo**, a neocloud venture to rent AI compute to US companies, targeting 10 GW of capacity by around 2030 (July 2026, per Bloomberg).

**Innovation signal:** SoftBank is the most aggressive "agents-talking-to-agents" builder in Japan. The A2A-with-TMF921 demonstration is an industry-standards-aligned multi-vendor agent story. Whoever governs the knowledge that these agents exchange will matter enormously.

**Pain points we can reasonably infer**
- Multi-agent systems fail silently when one agent's knowledge is stale or wrong. Diagnosing that requires provenance across agents.
- Industrial customers (MHI, factories) need knowledge from shop-floor SOPs and equipment manuals, not just network data.

**Synapt angle:** *Synapt Agent Gateway.* Synapt's Agent Connector already lets operators choose which identity systems to trust, register agents, grant each agent access to specific providers, issue tokens and review every issuance. That is exactly the control plane multi-vendor agent collaboration needs. Pitch it as the governed knowledge exchange for A2A-style operator–vendor agent networks. Pair it with the industrial angle for MHI-type customers: *Synapt for shop-floor SOPs.*

**Caution:** SoftBank has its own LTM and its own agent platform. The pitch must be "Synapt is the trust and knowledge plane under your agents," not "a replacement for your agents."

---

### 2.5 Rakuten Mobile (and Rakuten Symphony): the open-RAN autonomy leader

**Latest moves**
- **Nationwide RIC deployment.** The RAN Intelligent Controller now runs third-party rApps across the commercial network in Japan. Rakuten describes this as moving open-RAN ecosystem work from trials into large-scale operations.
- **TM Forum Level 4 autonomy validation** for RAN energy efficiency on a live network, with around 20% RAN energy conservation claimed through autonomous operations.
- **AI in RAN.** The RIC adjusts antenna tilt and base-station output automatically. Rakuten is working with Intel to bring AI inference closer to the cell edge.
- **Economics.** Q3 2026 loss narrowed as network investment accelerated. Base-station construction starts roughly doubled quarter on quarter. Rakuten expects subsidies of up to ¥148bn for domestic build-out through March 2029. It plans to reduce roaming reliance as its own network grows, and it is developing satellite services with AST SpaceMobile.
- **Gartner** (December 2025) describes Rakuten Mobile as "the company to beat" for AI in telecom mobile networks.
- **Executive thesis.** Rakuten's network leadership publicly argues that operators should own networks they can modify and audit, reach a self-healing network by 2030, and monetise network capability through outcome-priced "guarantee" services.

**Innovation signal:** Rakuten has the strongest *open ecosystem* posture in Japan. It wants third parties building on its platform, and it wants AI it can audit. Its executives use the word "audit" in public. That is the most direct opening for Synapt's explainability pitch.

**Pain points we can reasonably infer**
- A platform open to third-party rApps needs a shared, governed knowledge layer so that rApps do not contradict each other.
- A tight cost-per-bit mandate means every AI action must be justified. Explainability translates directly into operational confidence.

**Synapt angle:** *Synapt Evidence Layer.* Package Synapt as a partner-listed knowledge and explainability service on the RIC/rApp ecosystem. Each automated decision (energy, tilt, power) is logged with the passages, data and confidence that drove it. Support Rakuten's "guarantee economy" by producing auditable evidence that a service-level outcome was reached.

**Approach:** Target Rakuten Symphony's partner programme and Rakuten Mobile's Chief Data and AI Officer organisation. Lead with the energy and auditability case, which already has a published TM Forum validation.

---

### 2.6 Preferred Networks (PFN): the vertically integrated AI maker

**Latest moves**
- **Four-layer stack:** AI semiconductors (MN-Core), computing infrastructure, foundation models (PLaMo) and AI applications.
- **Japanese-optimised enterprise model** (22 June 2026) at comparable performance to leading foreign models at less than half the price, avoiding translation of Japanese prompts into English. Trained only on trusted domestic data sources.
- **PLaMo** family, including PLaMo Prime, and PLaMo 2.0 selected for government AI use.
- **Physical AI with Toyota's Frontier Research Center.** Robot tests are planned after PFN's next-generation processors launch in 2027.
- **Matlantis**, a materials-simulation service with Preferred Computational Chemistry.
- **Pharma research** collaboration (PFN-Mirai).

**Innovation signal:** PFN is building the whole stack. The cost and language advantages are real and sales-relevant.

**Pain points we can reasonably infer**
- Enterprise customers buy PLaMo for cost and language, but still ask for documentation grounding, citations and governance. Model vendors rarely own that layer.
- Pharma and manufacturing customers have strict provenance and audit needs.

**Synapt angle:** *Co-sell partnership.* Position Synapt as the **grounding and evidence layer** for PLaMo-based enterprise deployments, and as the knowledge pipeline for PFN's pharma and manufacturing customers. Offer joint reference architecture: PLaMo for generation, Synapt for knowledge and proof. Use Synapt's Knowledge Pack system to ship a manufacturing or pharma ontology pack as a joint asset.

---

### 2.7 Sakana AI: the evolutionary-intelligence lab

**Latest moves**
- **Sakana Fugu LLM service** released 22 June 2026.
- Products launched in 2026 include **Sakana Chat**, **Sakana Marlin** (a research service for businesses) and **Sakana Translate**.
- **MUFG partnership**: a three-year-plus collaboration to build banking-specific AI, announced in 2025.
- Research focus: collective intelligence, model orchestration, self-evolving AI and Japan-specific post-training.
- Reports indicate NVIDIA made a strategic investment and that David Ha/Llion Jones and Jürgen Schmidhuber (as science adviser) are involved. *Verify before quoting.*

**Innovation signal:** Sakana's core research is about *combining* models and agents. Orchestration is their differentiator, and orchestration is only as good as the knowledge each component can prove it used.

**Synapt angle:** *Synapt for banking and regulated AI.* The MUFG relationship is the strongest signal. Banks need explainable, auditable AI, and Synapt's Retrieval Pass Card, Explainability trace and PII masking map well onto that. Offer Synapt as the evidence and governance layer in Sakana-orchestrated bank deployments. Also explore Sakana Marlin as a research-service channel.

---

### 2.8 Hitachi, NEC and Fujitsu: the platform giants now partnered with Anthropic

These three have all announced strategic partnerships with Anthropic in 2026. They are the most important *channel* in the market because they sell to large enterprises and critical infrastructure.

#### Hitachi
- Anthropic partnership announced 19 May 2026. Lumada 3.0 is being strengthened and AI adoption is being driven across roughly 290,000 staff.
- **Physical AI** and social infrastructure are the strategic themes. Hitachi's pitch is "vertical differentiation": industry know-how combined with AI.
- **AI agent for optical-network control.** Hitachi has built an LLM-based agent that combines physical-layer monitoring data with natural-language instructions to set optical network devices. This is an agent that acts on infrastructure, which is exactly where provenance matters.
- **Generative AI for system development** built as small steps with designed prompts, for mission-critical systems.
- **AI-RAN research** with Keio and Tohoku universities.

**Synapt angle:** Hitachi's agent-acting-on-optical-network is an ideal first use case for *Synapt Evidence Layer*. Pitch Synapt as the knowledge and audit layer for Lumada-based physical-AI agents.

#### NEC
- Anthropic strategic collaboration announced 23 April 2026. NEC is embedding Claude into its BluStellar platform and deploying it to about 30,000 employees.
- NEC's Morita has stated that the partnership covers security, including frontier models' ability to find software vulnerabilities.
- NEC's cloud-native vRAN software is in DOCOMO's commercial 5G network, and NEC is active in OREX (open RAN) and AI-RAN.

**Synapt angle:** NEC is a *delivery partner for DOCOMO*. Synapt should be offered to NEC as a component inside its telco delivery kit, sold alongside DOCOMO's Fault Memory deployments.

#### Fujitsu
- Anthropic strategic partnership announced 27 May 2026. Fujitsu is pursuing a multi-model strategy combining its Takane and Kozuchi platforms with Anthropic's technology, targeting around 100,000 users.
- **Enterprise generative AI lifecycle platform** (announced January 2026, official launch expected July 2026) for autonomous model management, with on-premises options and a stated focus on hallucination prevention.
- **AI-RAN and 1FINITY open vRAN** on commercial off-the-shelf hardware. Fujitsu is also a partner in the AI-RAN blueprint with Amdocs and Supermicro.
- **xIPF Consortium** (10 April 2026) with SoftBank, NTT DATA, NEC and the University of Tokyo's Koshizuka Laboratory.
- Fujitsu's "Private AI Platform on PRIMERGY" and "Private GPT" make on-premises sovereign deployments a core offer.

**Synapt angle:** Fujitsu's hallucination-prevention ambition is a perfect opening. Synapt's Pass Card scores (knowledge store, graph, procedure, fusion, generation) directly answer "how do we know it did not hallucinate." Offer Synapt as a **certified knowledge and hallucination-risk module** for Fujitsu's private AI platform.

---

### 2.9 NTT DATA and the system integrators

In Japan, the SI (system integrator) layer controls most large enterprise and carrier IT budgets. NTT DATA is in the xIPF Consortium and is a major delivery partner for NTT and other carriers. Other key SIs and integrators include NEC, Fujitsu and Hitachi (above), plus the Japanese arms of Accenture, Infosys, TCS and Wipro.

**Synapt angle:** Run Synapt through SI channels rather than direct sales for large accounts. Build a **Synapt Partner Kit** (see Section 6) that SIs can deploy, brand and bill.

---

### 2.10 Emerging and adjacent players to watch

| Company | Why it matters | Synapt angle |
|---|---|---|
| **RADCOM** (Israel, with AI ops) | Selected by a major operator to provide AI-native assurance; competes for the same AIOps budget | Partner rather than compete: Synapt for knowledge, RADCOM for assurance signals |
| **DriveNets** (Israel, with telco network OS) | Operator networking software, growing in AI fabric | Possible integration for knowledge of network configuration |
| **Telehouse / KDDI data-centre** | AI inference is 60% of new orders | Sovereign AI factory knowledge layer |
| **Amdocs** | Field-validated multi-vendor AI-RAN blueprint | OSS/BSS knowledge layer inside Amdocs deployments |
| **ServiceNow** | Used in DOCOMO and StarHub roaming automation | Connector: Synapt as knowledge source for ServiceNow workflows |

---

## 3. Synapt Capability Map (Why It Fits)

| Japanese telco need | Synapt capability already built | Evidence in the product |
|---|---|---|
| Agents must cite what they used | Query agent with Provenance and Reasoning Trace | Answers show exact passages and documents |
| Trust in autonomous decisions | Explainability, Retrieval Pass Card | Scores 0–100 across five stages, with risk signals |
| Learn from recurring faults | Episodic memory mined from tickets and datasets | Mined episodes with confidence, salience and frequency |
| Use decades of Japanese manuals and tickets | Ingestion from files, Jira, Confluence, SharePoint, databases, tickets, source code | Pipeline stages, Pipeline Health |
| Telecom-specific ontology | Telecom knowledge pack and Telecom usecase workspace | Fault workspace answered from the telecom provider's knowledge |
| Governed agent access | Agent Connector with trusted identity systems, per-provider grants, token issuance and review | Full issuance audit |
| Tenant isolation for enterprise resale | Context Providers as isolated knowledge bases with their own graph and vectors | Per-provider access (read/write/update) |
| Security and sovereignty | Per-provider RBAC, PII detection and masking, encryption status, audit logs, session controls | Super Admin security console |
| Japanese-language operations | Console in 日本語, Japanese fonts, 西暦/和暦 date format, Language & labels, XLIFF export for translators | Personalize: Formats, Language & labels, Translation health |
| Quality monitoring at scale | Context Status, Graph Evals leaderboard, Context Monitoring with SLA breaches, Pipeline Health | Dashboards for NOC and governance teams |
| Test generation for software teams | TestCase Generation reports per pipeline run | Download and share reports |
| Multi-model architecture | Platform-level LLM key management with backup keys | LLM Key Manager role |

### 3.1 Honest gaps to close before the pitch

These are not in the product documentation supplied to us. Confirm with Synapt product management before promising them:

1. **Deployment topology.** Is there an on-premises or private-cloud deployment option, and does it run on Japanese infrastructure? The Sovereign Knowledge Kit depends on this.
2. **Data residency in Japan.** Where are ingested data and embeddings stored? This is the first question any Japanese carrier will ask.
3. **Japanese-language retrieval quality.** The UI is localised, but the query agent's performance on Japanese source documents needs benchmarking. Run the Graph Evals on a Japanese telecom corpus.
4. **Model choice.** Which LLMs are supported, and can a customer bring tsuzumi, PLaMo, Sarashina or Fugu? The LLM Key Manager suggests keys are platform-managed; confirm whether BYO model is supported.
5. **Standards.** Does the Agent Connector support A2A and TMF921 (the standards SoftBank and Samsung use)? If not, that is a roadmap item and a strong reason to build it.
6. **Certifications.** Japanese enterprise procurement often asks for ISMS (ISO 27001) and privacy certifications. Confirm current status.

---

## 4. Customer Problems Synapt Solves (Stated in Their Own Terms)

| Who says it | What they say (paraphrased from public material) | What Synapt does |
|---|---|---|
| Rakuten (executive thesis) | Operators need networks they can audit, with AI they can audit | Evidence Layer: every automated action carries its evidence trail |
| DOCOMO (agentic maintenance) | Recommend remediation across a million devices, in near real time | Fault Memory: grounded, source-linked remediation suggestions |
| KDDI (fault recovery) | Fault isolation gets harder as networks virtualise | Ticket-mined episodes plus graph reasoning across services and alarms |
| SoftBank (multi-agent LTM) | Agents must coordinate across vendors using shared standards | Agent Gateway: governed identities, grants and tokens for each agent |
| Fujitsu (hallucination prevention) | Enterprises need reliable generated information | Pass Card scoring and low-confidence flags |
| NTT (tsuzumi, sovereign LLMs) | Sensitive data must stay on-premises and be built from manuals | Sovereign Knowledge Kit with document-to-graph ingestion inside the boundary |
| Japanese enterprises (general) | Decisions go through 稟議 (ringi) approval and need written justification | Provenance exports and audit trails that fit the approval document |

---

## 5. Packaging Synapt for Japan: Five Concepts

### Package 1: Synapt Fault Memory
**For:** NTT DOCOMO, KDDI (and via NEC and NTT DATA)
**Problem:** Agentic fault-recovery needs memory of what worked before, grounded in tickets, SOPs and vendor manuals.
**Contents**
- Ingestion connectors for trouble-ticket systems, alarm runbooks, SOP repositories and vendor manuals (PDF and Japanese text).
- Telecom knowledge pack with fault, equipment, service and procedure entity types.
- Episodic-memory mining of recurring faults, with confidence and frequency.
- Agent Connector access for each network agent, so the fault agent queries Synapt and every answer carries provenance.
- Operator console in Japanese with 西暦/和暦 timestamps for shift logs.

**Success metric:** Mean time to diagnose; share of agent recommendations accepted by operators; percentage of recommendations with complete provenance.

**Pilot:** One regional network domain, six to eight weeks, with 2–3 years of historical tickets.

### Package 2: Synapt Evidence Layer
**For:** Rakuten Mobile (lead), SoftBank, Hitachi (for physical-AI agents)
**Problem:** Autonomous decisions (energy, tilt, power, optical settings) must be justified to operators, auditors and customers.
**Contents**
- Decision ledger linking each automated action to the data, passages and confidence that produced it.
- Retrieval Pass Card for each decision, exported as an audit artefact.
- Risk signals (hallucination risk, knowledge gaps, noise) surfaced to the NOC dashboard.
- Audit Logs and access decisions between services, exported to SIEM.
- Outcome evidence for "guarantee" style service agreements.

**Success metric:** Percentage of autonomous actions with complete evidence; audit preparation time; low-confidence escalations resolved per week.

**Pilot:** Energy-efficiency loop, where Rakuten already has a TM Forum Level 4 validation to reference.

### Package 3: Synapt Sovereign Knowledge Kit
**For:** NTT (tsuzumi), PFN (PLaMo), Sarashina (SoftBank), Fujitsu (Kozuchi) and government buyers
**Problem:** Domestic buyers want domestic models, in-country hosting, and governed knowledge pipelines.
**Contents**
- Reference architecture: domestic LLM for generation, Synapt for knowledge, provenance and governance, all inside the customer boundary.
- Deployment templates for on-premises and private cloud (subject to the gap confirmation in Section 3.1).
- Joint knowledge packs for pharma, manufacturing and finance, co-developed with PFN and NTT.
- Pre-validated Japanese-document ingestion (scanned PDFs, tables, charts) using tsuzumi 2 Vision-class models where licensed.

**Success metric:** Time to first production knowledge base; proportion of sovereign deployments; partner-sourced pipeline.

### Package 4: Synapt Agent Gateway
**For:** SoftBank (lead), Samsung-linked operator-vendor networks, NEC and Fujitsu (for multi-vendor agent platforms)
**Problem:** Multi-vendor agents need shared, governed knowledge and clear identity, not free access to everything.
**Contents**
- Agent Connector configured for multi-vendor identity trust, with per-agent provider grants and token review.
- Knowledge-exchange patterns for operator and vendor agents, aligned to A2A and TMF921 where supported (roadmap item).
- Cross-agent provenance: when agent B uses knowledge agent A supplied, the chain is recorded.
- Kill-switch and revocation for any agent identity.

**Success metric:** Number of governed agents in production; token issuances reviewed; cross-agent incidents traced to root cause.

### Package 5: Synapt Japanese Operations Studio
**For:** All accounts; a cross-cutting differentiator in every Japanese deal
**Problem:** Japanese enterprise and government buyers judge software on language, format and the ability to lock down the interface.
**Contents**
- Full 日本語 console with Japanese fonts for each language, and Japanese-specific date and time formats (西暦 and 和暦).
- Language & labels: glossary, AI-drafted translations with review, XLIFF export for translators.
- Organization-wide setup published by a Super Admin, with Text and Formats locked.
- History & backup of configuration, with undo and compare.
- Video tour in Japanese with captions and speed control, to accelerate training.

**Success metric:** Translation health (zero untranslated strings at go-live); adoption of Japanese UI; training time per user.

---

## 6. Go-to-Market Motion for Japan

### 6.1 Route to market
1. **Direct, for the three carriers.** Executive sponsor in Network Division or Operations; technical champion in the AI or data organisation.
2. **Through SIs, for large enterprises and carriers.** NTT DATA, NEC, Fujitsu, Hitachi and Japanese arms of global integrators. Offer a Synapt Partner Kit with training, reference architecture and deal registration.
3. **Co-sell, for model makers.** PFN, NTT (tsuzumi), SoftBank (Sarashina, LTM) and Sakana. Joint reference architectures and joint marketing.
4. **Marketplaces and ecosystems.** Rakuten Symphony partner programme; Anthropic partner ecosystem through NEC, Hitachi and Fujitsu; AWS and Azure marketplaces where carriers already buy.

### 6.2 Commercial model options (for discussion, not priced)
- **Platform licence** per provider (fits Context Provider model).
- **Volume tier** by ingested document count or graph size.
- **Outcome-linked** component for Rakuten-style guarantee economies (fees tied to audited outcomes).
- **Sovereign deployment** premium for on-premises or private cloud.

### 6.3 Japanese buying behaviour to design for
- **稟議 (ringi) approval.** Buyers need a written proposal that circulates through several departments. Provide a ready-to-use ringi-style business case template in Japanese.
- **Consensus and trust over speed.** Pilot first, then scale. Reference customers matter more than benchmarks.
- **Relationship continuity.** Assign a named account lead who stays for years, and hold regular on-site reviews.
- **Documentation quality.** Japanese buyers read specifications closely. Provide bilingual documentation and Japanese release notes.

---

## 7. Objections and Responses

| Objection | Response |
|---|---|
| "We are building our own agents and LLM." | Synapt is model-agnostic and works under your agents. It gives your agents grounding, provenance and governance, which your in-house team would otherwise have to build. |
| "Our data cannot leave Japan." | Sovereign Knowledge Kit deploys inside your boundary. *(Confirm topology before using this line, see Section 3.1.)* |
| "NTT or SoftBank will offer this themselves." | They offer models and platforms. Synapt is the independent evidence and governance layer, deliberately neutral across model vendors, which large carriers value when they multi-source. |
| "The Japanese language will not be handled well." | Show the Japanese console and a benchmark on a Japanese telecom corpus. Do not claim parity until Graph Evals on Japanese data are complete. |
| "AI regulation is light, so why spend now?" | The rules are light; the operational stakes are not. Operators can be held to outages and SLAs. Evidence is what lets a team act faster with confidence. |
| "We already have ticket tools with analytics." | Synapt does not replace ticketing. It mines tickets into episodic memory and grounds agent answers in them, with provenance. |

---

## 8. A 90-Day Launch Plan

**Days 1–30: Prepare**
- Close the gaps in Section 3.1 with Synapt product and engineering.
- Build the Japanese telecom reference corpus and run Graph Evals.
- Create the Japanese ringi business-case template and the Partner Kit.
- Identify one named champion each at DOCOMO, KDDI, SoftBank and Rakuten Mobile through existing Prodapt relationships.

**Days 31–60: Engage**
- Demonstrate Fault Memory on anonymised historical tickets for DOCOMO and KDDI.
- Present the Evidence Layer to Rakuten Mobile's AI and data organisation, anchored on the energy-efficiency validation.
- Meet NEC, Fujitsu and Hitachi partner teams to agree on channel terms.
- Propose a joint reference architecture to PFN and NTT.

**Days 61–90: Pilot**
- Launch one paid pilot with a carrier (target: Fault Memory in one regional domain).
- Sign one SI partner agreement.
- Publish a Japanese-language case study once the pilot has results.
- Plan the SoftBank Agent Gateway proof of concept, timed ahead of MWC27.

---

## 9. Risks and Watch-Points

| Risk | Why it matters | Mitigation |
|---|---|---|
| Carriers build in-house | Strong AI teams at all three carriers | Lead with the trust and audit layer, not with generation |
| Sovereign-deployment gap | Could eliminate Japanese carriers as buyers | Close Section 3.1 items before pitching sovereignty |
| Japanese-language quality | A weak result would damage credibility quickly | Benchmark on real Japanese telecom data first |
| Model-vendor lock-in | Model makers may bundle their own grounding | Stay model-agnostic; co-sell instead of compete |
| Long sales cycles | Ringi approval and pilots take months | Budget for 9–18 month cycles; win through pilots |
| Standards drift (A2A, TMF921) | Agent interoperability standards are still moving | Track closely; treat support as a roadmap commitment |
| Event timing | MWC27 and NTT R&D Forum drive announcements | Plan demonstrations and content around these dates |

---

## 10. Calendar of Japan AI and Telecom Moments

- **November 18–25, 2026**: NTT R&D Forum 2026 (tsuzumi manual-tuning technique shown).
- **Late February–early March 2027 (expected)**: MWC27 Barcelona (SoftBank LTM feature stand).
- **Ongoing 2027**: Preferred Networks next-generation AI processors; PFN–Toyota physical-AI robot tests.
- **FY2026 (through March 2027)**: KDDI "AI for Network" rollout across Japan.
- **October 2026 onward**: Sarashina rollout to SoftBank Western Japan data centres.
- **By 2029**: Rakuten Mobile domestic build-out target (subsidy-linked).
- **By 2030**: Rakuten self-healing network ambition; SoftBank SB Neo 10 GW target.

---

## 11. Source Register

*All sources were accessed through web search on 3 December 2026. Press releases are primary; trade-press articles are secondary. Items marked "unverified" should be checked against primary sources before external use.*

**NTT DOCOMO**
- DOCOMO press releases, 2026 index: https://www.docomo.ne.jp/english/info/media_center/pr/2026/
- Agentic AI commercial deployment (25 Feb 2026): https://www.docomo.ne.jp/english/info/media_center/pr/2026/0225_01.html
- vRAN AI demonstration (25 Feb 2026): https://www.docomo.ne.jp/english/info/media_center/pr/2026/0225_02.html
- Low-latency AI video analytics with NTT (2 Mar 2026): https://group.ntt/en/newsrelease/2026/03/02/260302a.html
- Cold-start prediction model, RecSys 2026 (28 Sep 2026): https://www.docomo.ne.jp/english/info/media_center/pr/2026/0928_00.html
- Japan Industry News coverage of agentic AI: https://www.japanindustrynews.com/2026/02/ntt-docomo-launches-agentic-ai-system-for-enhanced-network-operations/

**NTT Group / tsuzumi**
- tsuzumi 2 launch (20 Oct 2025): https://group.ntt/en/newsrelease/2025/10/20/251020a.html
- tsuzumi 2 update and Vision model (19 May 2026): https://group.ntt/jp/newsrelease/2026/05/19/260519a.html
- Manual-based LLM tuning technology (12 Nov 2026): https://digitalpr.jp/pdf.php?r=148123
- tsuzumi 2 technical overview: https://www.rd.ntt/e/research/LLM_tsuzumi.html
- Japan Business Insider feature on NTT's LLM strategy (April 2026): https://www.businessinsider.jp/article/2604-ntt-tsuzumi-ai-business-tool/

**KDDI**
- Power-to-Connect 2028 mid-term strategy (27 May 2026): https://www.kddi.com/extlib/files/english/corporate/ir/library/presentation/2026/pdf/kddi_260527_e_plan_INeC9Y.pdf
- Telecompaper coverage of the strategy: https://www.telecompaper.com/news/kddi-launches-three-year-ai-strategy-with-infrastructure-and-enterprise-focus--1570891
- Multi-AI base-station optimisation (18 Feb 2026): https://newsroom.kddi.com/english/news/detail/kddi_nr-935_4344.html
- Telecom Review Asia coverage: https://www.telecomreviewasia.com/news/technology-news/28587-kddi-rolls-out-multi-ai-system-to-autonomously-optimize-base-stations/
- Fault-recovery AI agent coverage: https://hellomarvisaitoday.com/articles/a12d74f9-8187-4831-a825-d4b095ba063f
- TelecomTV MWC26 interview: https://www.telecomtv.com/content/digital-platforms-services/mwc25-how-kddi-s-omnichannel-approach-is-putting-customers-first-55047/
- Data-centre AI inference share (Apr–Sep 2026): https://fourweekmba.com/ai-kddi-says-60-of-new-data-center-orders-are-for-ai-inference/

**SoftBank**
- GSMA Open-Telco benchmark result for LTM (30 Mar 2026): https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260330_02/
- Multi-AI agent platform within LTM (12 Mar 2026): https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260312_02/
- Telco AI Cloud vision (2 Mar 2026): https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260302_03/
- Telecom infrastructure for the AI era (MWC 2026): https://mwc.vporoom.com/2026-03-06-SoftBank-Corp-Evolves-Telecom-Infrastructure-for-the-AI-Era-From-Carrying-Data-to-Orchestrating-Intelligence
- Sarashina on Oracle Alloy (16 Apr 2026): https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260416_02/
- Autonomous network with Samsung using LTM (15 Oct 2026): https://www.softbank.jp/en/corp/technology/research/topics/235/
- SoftBank News on the Samsung collaboration (2 Dec 2026): https://www.softbank.jp/en/sbnews/entry/20261202_01
- SB Neo neocloud (Bloomberg, Jul 2026): https://www.bloomberg.com/news/articles/2026-07-02/softbank-launches-ai-cloud-unit-with-plans-to-tap-10-gigawatt-capacity

**Rakuten Mobile / Rakuten Symphony**
- RIC nationwide deployment and third-party rApps: https://symphony.rakuten.com/newsroom/rakuten-mobile-and-rakuten-symphony-advance-open-ran-innovation-with-third-party-rapp-integration-and-nationwide-ric-deployment
- TM Forum Level 4 validation, RAN energy efficiency: https://symphony.rakuten.com/newsroom/rakuten-mobile-receives-world-first-level-4-autonomy-validation-for-ran-energy-efficiency-optimization-in-a-live-open-ran-network-from-tm-forum
- Rakuten AI overview: https://symphony.rakuten.com/ai-overview
- Gartner insight, AI vendor race (8 Dec 2025): https://www.gartner.com/en/documents/7256930
- Q3 financial coverage (RCR Wireless, Nov 2026): https://rcrwireless.com/20261116/5g/rakuten-mobile-network
- O-RAN foundation and Intel edge inference (RCR Wireless, Sep 2026): https://rcrwireless.com/20260925/open_ran/rakuten-mobile-o-ran

**Preferred Networks and Sakana AI**
- PFN Japanese-optimised enterprise model (22 Jun 2026): https://asia.nikkei.com/business/technology/artificial-intelligence/japan-s-preferred-networks-debuts-ai-priced-less-than-half-of-openai-models
- Japan's sovereign AI alliance, including Sakana Fugu and PFN–Toyota (Asia Times, Jul 2026): https://asiatimes.com/2026/07/japan-rallies-tech-giant-alliance-to-build-sovereign-ai/
- Sakana AI product overview: https://www.rankred.com/japanese-ai-companies/

**NEC, Hitachi, Fujitsu**
- Partnership overview with Anthropic (BigGo Finance): https://finance.biggo.com/news/tqgDaZ4BaoGGrU-IWWD5
- Competitive comparison, 2026 edition (zephel01 / note.com): https://note.com/zephel01/n/n4993598ac473?hl=en
- Hitachi Technology 2026, AI & Software Services: https://www.hitachi.com/en/insights/hitachihyoron/hitachi-technology/2026/05/
- Hitachi Technology 2026, One Hitachi initiatives (AI agent for APN): https://www.hitachi.com/en/insights/hitachihyoron/hitachi-technology/2026/22/
- Fujitsu IR Day 2026 presentation: https://resources.global.fujitsu/prir/2026/09/2026-IRDay-02-en.pdf
- Fujitsu enterprise generative AI platform (HPCwire, Jan 2026): https://www.hpcwire.com/off-the-wire/fujitsu-launches-platform-for-managing-and-operating-generative-ai-systems/
- Telecom and wireless insights, June 2026: https://tecknexus.com/telecom-wireless-insights-june-2026/
- AI-RAN outlook (Fierce Network): https://www.fierce-network.com/wireless/ai-ran-2026-what-lies-ahead
- Top 5G-Advanced providers, incl. NEC (TelecomLead, Dec 2026): https://telecomlead.com/telecom-equipment/top-5g-advanced-technology-providers-in-2026-telecom-customers-network-projects-investments-and-ai-ran-128898

**Policy**
- Second AI Basic Plan, provisional English translation (14 Jul 2026): https://www8.cao.go.jp/cstp/ai/ai_plan/aiplan_eng_20260714.pdf
- First AI Basic Plan (16 Jan 2026 translation): https://www8.cao.go.jp/cstp/ai/ai_plan/aiplan_eng_20260116.pdf
- OECD.AI Policy Navigator, the AI Act: https://oecd.ai/en/dashboards/policy-initiatives/act-on-promotion-of-research,-development,-and-utilization-of-artificial-intelligence-related-technologies
- White & Case, Japan's first AI legislation: https://www.whitecase.com/insight-alert/japans-first-ai-legislation-becomes-law-focus-promoting-research-and-development-no
- Chambers, AI regulation in Japan: https://chambers.com/articles/recent-ai-practice-related-developments-in-japan
- Analysis of promotion versus regulation (Oct 2026): https://www.keaipublishing.com/en/journals/risk-sciences/news/why-japan-chose-to-promote-ai-rather-than-regulate-it-and-where-that-strategy-hits-its-limits/

---

## Appendix A: Items Requiring Verification Before External Use

1. METI sovereign-AI budget figure (¥1.23 trillion), sourced only from an aggregator.
2. NVIDIA investment in Sakana AI, sourced only from secondary commentary.
3. Synapt deployment topology, data residency and BYO-model support (Section 3.1).
4. Japanese-language retrieval performance (no benchmark yet).
5. Any ISMS or privacy certification claims.
6. Rakuten executive thesis (sourced from a public professional profile, not a formal publication).
7. Expected dates for MWC27 and PFN's 2027 processors (based on announced plans).

*End of dossier.*
