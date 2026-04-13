# Clean Room UI Databricks App: Comprehensive Research Report

**Research Date:** 2026-04-13
**Purpose:** Evaluate building a production-ready Clean Room UI Databricks App for customer deployment
**Key Decision:** AdTech-specific vs. general-purpose scoping
**Status:** Research complete -- all findings verified from public docs, Glean internal intel, and web sources

---

## Executive Summary

**The opportunity is real, confirmed, and has a 12+ month runway.**

Databricks Clean Rooms (GA Feb 2025, all clouds by June 2025) is a powerful data collaboration primitive -- but it has **zero native audience/segment builder UI**. Non-technical users (media planners, data partnership teams, clinical researchers, fraud analysts) cannot use it without writing Python or SQL notebooks. The internal Clean Rooms product team acknowledges this gap: a "business-user-friendly entry point" is on the roadmap but has been repeatedly deprioritized -- now targeting **July 2027 at earliest**. The "Codeless Clean Rooms" initiative focuses on marketplace templates that hide notebook code, not a full interactive UI.

Meanwhile, **every major competitor** (LiveRamp, Snowflake, InfoSum, Decentriq, Optable) ships a no-code UI for business users. This is Databricks' most visible gap in the $3.2B clean room market.

**Recommendation:** Build a **general-purpose Clean Room UI** with **AdTech as the first vertical template**. The core platform (clean room lifecycle, privacy controls, collaboration, execution) is ~50-60% of the work and reusable across all verticals. AdTech customizations (identity resolution, DSP activation, reach/frequency) add ~40-50% more feature surface but can be built as modular plugins. This approach captures the full $18.6B TAM (projected 2034) rather than limiting to AdTech's ~55-65% share, while still delivering the most compelling demo for the AdTech vertical first.

**Prior art exists:** SA Amelia Chu has already built an "Audience Activation Clean Room App." Connect with her before building.

---

## Table of Contents

1. [Internal State of Play](#1-internal-state-of-play)
2. [AdTech-Specific vs. General-Purpose: The Scoping Decision](#2-adtech-specific-vs-general-purpose-the-scoping-decision)
3. [Commercial Landscape & Competitor Analysis](#3-commercial-landscape--competitor-analysis)
4. [Competitor Workflow Deep Dives](#4-competitor-workflow-deep-dives)
5. [Databricks Clean Rooms: Current Technical Capabilities](#5-databricks-clean-rooms-current-technical-capabilities)
6. [Databricks Apps: Building the UI Layer](#6-databricks-apps-building-the-ui-layer)
7. [Recommended Architecture](#7-recommended-architecture)
8. [Build Plan & Phasing](#8-build-plan--phasing)
9. [Sources](#9-sources)

---

## 1. Internal State of Play

### What the Product Team IS Building

| Initiative | Status | Details |
|---|---|---|
| **Codeless Clean Rooms** | Spec exists (Confluence) | Templates that hide notebook code from consumers. Focus on identity resolution use cases. ID providers (LiveRamp, Acxiom, Epsilon, TTD, Deloitte) requested this. |
| **Clean Room Templates in Marketplace** | In progress | One-click install of pre-configured clean rooms via Marketplace. "Freshly created clean rooms immediately show a link to this marketplace listing." Originated as a hackathon project. |
| **Identity Resolution built-in** | Launch tracker exists | "One click create CR with ID provider" via jar tasks. |
| **"Dedicated entrypoint & new UX"** | Deprioritized, slipping | A business-user-friendly entry point. Was Priority 0.5 in Q4 FY26, slipped to Q1 FY27, now **targeting July FY27 (~July 2027 calendar)**. |
| **New "Share" section in UI** | Coming (2026) | Unified entry point for Delta Sharing and Clean Rooms, replacing scattered sub-tabs. |

### What the Product Team is NOT Building (Soon Enough)

- A full **Databricks App UI layer** for business users to manage Clean Rooms end-to-end
- An **audience/segment builder** with drag-and-drop definition
- **Overlap visualization** (reach, frequency, match rate dashboards)
- **Activation workflow** from segment → Delta Sharing → DSP/partner

A Google Slides presentation ([internal link](https://docs.google.com/presentation/d/1WB5MwFhaPLO5m1Z3P627oYyTV11EfBpB6AeMR6h6t50)) explicitly envisions "Expose Clean Rooms based workflows through familiar App UIs" and "Deploy Databricks App UI Layer for business users" -- but this vision is not on the near-term product roadmap.

### Prior Art from the Field

| Who | What | Status |
|---|---|---|
| **Amelia Chu** (SA) | Audience Activation Clean Room App | Built and demo'd at Ad Tech workshops. **Contact her first.** |
| **Samba TV** | Clean Rooms App - Client Facing (UCO) | Live UCO for audience activation via clean rooms |
| **APJ team** | Audience Activation with Databricks Apps & Clean Room | Demo'd in APJ region |
| **Affinity Solutions** | Clean Room implementation for privacy-safe transaction data | Active UCO, evaluating migration FROM Snowflake clean rooms |

### Key Internal Resources

| Resource | Link |
|---|---|
| Clean Rooms Field Guide (go/cleanrooms/fieldguide) | [Google Doc](https://docs.google.com/document/d/15B3yrNubBqLjXJXKJy5X64GK6-MCEG4JQBnJTrb3bdY) |
| Clean Rooms Overview (go/cleanroom/overview) | [Google Doc](https://docs.google.com/document/d/1aZiuCmr4v8yQ97NHKUuM8_Yzra1UokSVfcLIUR2Jqag) |
| Clean Rooms Battlecard | [Google Slides](https://docs.google.com/presentation/d/19B1W0KeTPl88zYQlrknSQmYEgThttwxwTqNpXV6SPws) |
| "App UI for Business Users" deck | [Google Slides](https://docs.google.com/presentation/d/1WB5MwFhaPLO5m1Z3P627oYyTV11EfBpB6AeMR6h6t50) |
| Codeless Clean Rooms spec | [Confluence](https://databricks.atlassian.net/wiki/spaces/UN/pages/5140808279) |
| Clean Room Template in Marketplace spec | [Confluence](https://databricks.atlassian.net/wiki/spaces/UN/pages/5143167840) |
| Q1 FY27 Roadmap Baseline (go/baseline) | [Google Doc](https://docs.google.com/document/d/1vL-8fu65LHY6P_VSj3kiYZMNW6OI_MLT0mzt8Okvuwg) |
| Identity Resolution Launch Tracker | [Google Doc](https://docs.google.com/document/d/1CrXIzHBVzN_0qrjCz0wrh-Nn8pNUM2TpY7GiwszJQk4) |
| Clean Rooms Demo Scripts | [Google Doc](https://docs.google.com/document/d/1nlqQ-WSlHsrMtU8_IT26y24SRk8-lrMXhU2QzorqIWQ) |
| CES 2026 Event Report | [Google Doc](https://docs.google.com/document/d/111SWMTYPKu-9EPya0YrZMzZ3ZIGA7sTYBO3oW0KiwEU) |

### Key People

| Person | Role |
|---|---|
| **Akram Chetibi** | PM lead for Sharing/Marketplace/Cleanroom |
| **DJ Sharkey** | Engineering (active in #cleanrooms Slack) |
| **Catherine Cui** | UI Engineering |
| **Mengxi Chen** | SDM |
| **Amelia Chu** | SA who built the Audience Activation Clean Room App |

### Bottom Line on Internal Alignment

The product team acknowledges the need but has deprioritized it. Your app has a **12+ month runway** before anything comparable ships. The "Codeless Clean Rooms" initiative (templates) and your app (full UI) are complementary -- your app could consume marketplace templates while adding the interactive experience layer. The battlecard positions LiveRamp and Habu as **partners** (not competitors), meaning your app should integrate with their identity resolution capabilities, not replace them.

---

## 2. AdTech-Specific vs. General-Purpose: The Scoping Decision

### Market Size

| Metric | Value |
|---|---|
| Global clean room market (2025) | **$3.2 billion** |
| Projected (2034) | **$18.6 billion** (21.7% CAGR) |
| AdTech share of clean room market | **~55-65%** (~$1.42B in 2024 for advertising alone) |
| Healthcare clean room CAGR | **25.3%** (fastest-growing, outpacing AdTech) |
| Financial services share | **~12.4%** of total |
| Telecom share | **~7.3%** of total |

**Key signal:** IDC published **two separate** MarketScape reports in 2025 -- one for "Advertising and Marketing Use Cases" and one for general data clean room technology -- confirming the market is bifurcating.

### Who Uses Clean Rooms Outside AdTech?

| Vertical | Use Cases | Notable Adopters |
|---|---|---|
| **Healthcare / Life Sciences** | Clinical trial recruitment, RWE generation, payer-provider analytics, pharma marketing measurement. FDA endorsed privacy-preserving computation for RWE submissions in 2025. | Pfizer, Roche, Novartis, HealthVerity (Databricks partner) |
| **Financial Services** | Cross-institution fraud detection, AML collaboration, KYC matching, credit scoring enhancement. UK banks sharing live fraud data under ECCTA legislation. | Mastercard (Databricks CR customer), Intuit (Databricks CR customer), Barclays, HSBC |
| **Retail / CPG** | Retail media networks, CPG sales uplift measurement, closed-loop reporting. Only 48% of US retail media networks currently offer clean room capabilities. | CVS Media Exchange, Albertsons, Kroger 84.51 |
| **Telecom** | Cross-device identity, SIM swap fraud collaboration, smart city/mobility, roaming analytics. | T-Mobile (Databricks partner) |
| **Government / Public Sector** | Cross-agency citizen benefits analysis, smart city initiatives. | Microsoft government partnerships |

### Feature Decomposition: Universal vs. AdTech-Specific

**Universal features (all verticals need these -- ~50-60% of total work):**
- Clean room creation, lifecycle management, and configuration
- Partner invitation and multi-party collaboration management
- Data sharing configuration (tables, columns, access policies)
- Privacy controls (k-anonymity thresholds, output restrictions, audit logging)
- Notebook/query execution and monitoring
- Results visualization and export with governance
- Role-based access control and permissions
- Compliance and audit trail reporting

**AdTech-specific features (~40-50% additional surface area):**

| Feature | Complexity | Impact |
|---|---|---|
| **Audience Overlap Analysis** (reach/frequency) | Medium | High -- this is the #1 demo moment |
| **Identity Resolution connectors** (MAID/HEM/UID2/RampID) | High | High -- requires partner API integrations |
| **DSP Activation** (TTD, DV360, Magnite, Amazon DSP) | High | High -- completes the workflow |
| **Lookalike Modeling** | High | Medium -- requires ML pipeline |
| **Attribution / Measurement** | High | Medium -- multiple methodologies needed |
| **K-Anonymity with ad-specific thresholds** | Medium | Medium -- privacy controls are universal; ad thresholds are the delta |
| **Campaign Planning Workflows** | Medium-High | Medium -- domain-specific UI/UX |
| **Retail Media Closed-Loop Reporting** | High | Medium -- requires retailer schema support |

**Other vertical templates (future):**

| Vertical | Key Custom Features |
|---|---|
| **Healthcare** | HIPAA compliance controls, clinical trial matching templates, RWE study designs, de-identification validation |
| **Financial Services** | Fraud pattern detection templates, AML workflows, KYC matching, regulatory reporting |
| **Retail/CPG** | POS data schema support, sales uplift analysis, basket analysis, loyalty matching |

### The Recommendation: General-Purpose Core + AdTech First Template

**Build general-purpose. Ship AdTech first.**

| Factor | AdTech-Only | General-Purpose + AdTech Template |
|---|---|---|
| **Addressable market** | ~$1.42B (55-65%) | ~$3.2B (100%) |
| **Build time to MVP** | 4-6 weeks | 5-8 weeks (~20-30% more upfront) |
| **Reusability** | Low -- locked to one vertical | High -- healthcare, FSI, retail templates follow |
| **Demo story** | Strong for AdTech deals | Strong for AdTech AND every other vertical |
| **Promo narrative** | "SA built an AdTech app" | "SA built a platform that works for any industry" -- broader impact story |
| **Customer demand** | Confirmed (IAS, Weather Co, Adstra, Samba TV) | Confirmed across verticals (Mastercard, Intuit, HealthVerity) |
| **Risk** | Narrow -- if AdTech focus shifts, app is orphaned | Diversified -- always relevant to some vertical |

**How impactful are AdTech customizations?**

Very impactful for AdTech deals, but **modular**. The AdTech layer (identity resolution, DSP activation, reach/frequency, attribution) is what turns a "nice clean room UI" into a "this replaces our LiveRamp workflow" conversation. Without it, you have a general CRUD interface; with it, you have a competitive weapon against Snowflake and LiveRamp. But the key insight is that these features can be **pluggable modules**, not hardcoded into the core. The same plugin architecture that adds "Audience Overlap" for AdTech adds "Clinical Trial Matching" for healthcare or "Fraud Ring Detection" for financial services.

**The 20-30% additional upfront cost** of building the abstraction layer pays for itself the moment you (or another SA) needs a second vertical template.

---

## 3. Commercial Landscape & Competitor Analysis

### Market Overview

The data clean room market is dominated by 8 major players, each with distinct positioning:

| Competitor | Positioning | No-Code UI | ML/AI Flexibility | Identity Resolution | Cross-Cloud |
|---|---|---|---|---|---|
| **LiveRamp (Habu)** | Full-stack identity + clean room + activation | Strong (NL audience builder) | Limited | RampID (best-in-class) | Yes |
| **Snowflake** | Warehouse-native clean rooms | Moderate (template-based) | Limited | None built-in | Improving |
| **InfoSum (WPP)** | Non-movement privacy, media network | Strong (drag-and-drop) | Limited | Synthetic IDs | Yes |
| **Decentriq** | Confidential computing (TEE) | Yes (point-and-click) | Limited | None built-in | Yes |
| **AWS Clean Rooms** | AWS-native SQL/PySpark analytics | No | Good (PySpark) | Entity Resolution service | No (AWS only) |
| **Google ADH/PAIR** | Google ad ecosystem measurement | No | No | PAIR triple-key | No (GCP only) |
| **AppsFlyer DCR** | Mobile app attribution | Moderate | Limited | Attribution IDs | N/A |
| **Optable** | Publisher-first, agentic AI | Yes (AI-powered) | Limited | Private ID graph | Yes (Flash) |
| **Databricks** | Open, flexible, ML-native | **No** | **Best** | **None built-in** | Yes (Federated preview) |

### Databricks' Competitive Position

**Databricks' core advantage:** Unmatched flexibility. Run arbitrary Python/PySpark/SQL notebooks in the clean room. Train ML models on combined data. Use MLflow, Spark, and the full Databricks ecosystem. No other clean room can do this.

**Databricks' core gap:** No no-code UI. Every competitor except AWS and Google ADH has one. This is the gap your app fills.

### Summary Comparison: Pros & Cons vs. Databricks

#### LiveRamp (Habu) -- The Identity Giant

**How it works:** LiveRamp acquired Habu (Jan 2024, ~$200M). Combines Habu's clean room orchestration with RampID identity resolution and 1,000+ activation destinations. Users describe audiences in natural language; AI generates multi-source segments. "Quick Start Media Insights" templates provide ready-to-use measurement.

| Pros vs. Databricks | Cons vs. Databricks |
|---|---|
| Far superior no-code UI for business users | Less flexible for custom ML/AI workloads |
| RampID identity graph has best match rates (200+ markets) | Vendor lock-in to LiveRamp identity ecosystem |
| Pre-built measurement templates (attribution, incrementality) | More expensive for data science use cases |
| Largest activation network to walled gardens | Cannot run arbitrary Python/Spark in clean room |
| Cross-cloud without requiring same platform | Less suited for non-marketing use cases |
| Natural-language AI audience builder | Dependent on LiveRamp's pricing model (~$0.50-$2.50/1K profiles) |

**Pricing:** Consumption-based SaaS. ~$0.50-$2.50 per 1,000 matched profiles. Enterprise contracts negotiated directly.

---

#### Snowflake Data Clean Rooms -- The Direct Competitor

**How it works:** Built on Snowflake's Samooha acquisition (late 2023). Provider creates a clean room, links datasets, selects templates (Audience Overlap & Segmentation, SQL Query, or custom). Consumer runs analysis via UI forms. Differential privacy auto-applied.

| Pros vs. Databricks | Cons vs. Databricks |
|---|---|
| Better no-code UI (point-and-click audience overlap) | Both parties must be on Snowflake |
| Simpler setup for Snowflake-native orgs | Limited ML/AI capabilities |
| No per-collaborator daily fee (standard credits) | Cannot run Python/PySpark natively |
| Multi-provider support (2026 preview) | Custom templates require API development |
| Built-in overlap statistics with visual breakdowns | Fewer templates in UI (only 2 natively) |

**Pricing:** Standard Snowflake credit consumption ($2-$4/credit on-demand). No separate clean room charge.

**Key insight:** Snowflake's template layer is precisely what Databricks lacks. Your app should aim to match Snowflake's Audience Overlap & Segmentation template UX, then exceed it with Databricks' ML/AI flexibility.

---

#### InfoSum (WPP) -- The Privacy Purist

**How it works:** WPP acquired InfoSum (April 2025, ~$150M). Data never moves -- each party keeps data in their own "Bunker" or "Beacon." Drag-and-drop audience builder with identity bridging (third-party graphs as intermediaries). Federated learning for audience expansion.

| Pros vs. Databricks | Cons vs. Databricks |
|---|---|
| Strongest privacy architecture (data never moves) | Now WPP-owned -- independence questioned |
| Superior UI for non-technical media planners | Less flexible for free-form data science |
| Massive pre-built media owner network (Netflix, Samsung, etc.) | No arbitrary code execution |
| Best match rate optimization with identity bridging | Access may be restricted to WPP ecosystem |
| No collaborator cap | Not suitable for non-marketing use cases |

**Pricing:** Enterprise-only. Post-acquisition, likely bundled into WPP/GroupM media services.

---

#### Decentriq -- The Regulated Industries Play

**How it works:** Confidential computing (TEE) -- data encrypted even during processing. Each participant encrypts data before it enters the clean room. Supports lookalike modeling inside the TEE. Strong for regulated industries.

| Pros vs. Databricks | Cons vs. Databricks |
|---|---|
| Hardware-level privacy (TEE vs. Databricks' policy-based) | Less flexible for custom ML/AI |
| Better for regulated industries (banking, healthcare) | Smaller ecosystem and partner network |
| No collaborator cap | Higher latency for large datasets |
| Neutral -- not tied to any cloud provider | No data lakehouse capabilities |
| Easier publisher-advertiser workflow | No arbitrary SQL/Python execution |

**Pricing:** Enterprise custom only. No free tier.

---

#### AWS Clean Rooms -- The Infrastructure Play

**How it works:** AWS-native. Up to 10 members per collaboration. Analysis rules define allowed query types and column restrictions. SQL or PySpark queries. Optional differential privacy overlay.

| Pros vs. Databricks | Cons vs. Databricks |
|---|---|
| More transparent pricing ($0.656-$4.00/CRPU-hour) | AWS-only (no cross-cloud) |
| Free tier (9 CRPU-hours/month for 12 months) | No no-code audience builder |
| Native differential privacy | Complex IAM management |
| PySpark support (up to 256 CRPUs) | No built-in identity graph or activation network |
| AWS Entity Resolution integration | Requires significant engineering for setup |

**Pricing:** Usage-based. SQL: $0.656/CRPU-hr. PySpark: $4.00/CRPU-hr. ML Lookalike: $0.04/1K profiles (training).

---

#### Google ADH / PAIR -- The Walled Garden

**How it works:** ADH: SQL queries in BigQuery joining first-party data with Google's ad exposure data. 50+ user minimum per result row. PAIR: Triple-key encryption for publisher-advertiser first-party matching via DV360.

| Pros vs. Databricks | Cons vs. Databricks |
|---|---|
| Only way to access Google's event-level ad data | Google-ecosystem only |
| ADH access is free (BigQuery costs only) | Strict privacy thresholds (50-user min) |
| PAIR enables deterministic matching without cookies | SQL-only, no Python/PySpark |
| Massive reach into Google ad ecosystem | Not suitable for non-Google measurement |

**Pricing:** ADH is free. Costs are BigQuery compute/storage.

---

#### AppsFlyer DCR -- The Mobile Specialist

**How it works:** Part of AppsFlyer's Privacy Cloud. Mobile app measurement and attribution. AI-powered attribution with fraud detection. Walled garden measurement (Meta, Google, TikTok).

| Pros vs. Databricks | Cons vs. Databricks |
|---|---|
| Best-in-class mobile app attribution | Mobile-only focus |
| Built-in fraud detection | No custom ML/AI workloads |
| Pre-integrated with mobile ad networks | Limited to marketing use cases |
| Impact measurement isolating true lift | Vendor lock-in to AppsFlyer |

**Pricing:** Enterprise add-on. Tiered by MAUs and attribution events.

---

#### Optable -- The Agentic Innovator

**How it works:** End-to-end publisher platform. Private identity graphs from onboarded data. Open-source PSI protocols. **Pioneering agentic AI** -- Planner Agent automates RFP-to-activation; Audience Agent embedded in PubMatic's AgenticOS.

| Pros vs. Databricks | Cons vs. Databricks |
|---|---|
| Agentic AI automates ad planning (first mover) | Advertising/publishing focus only |
| Omnichannel identity (web + mobile + CTV + audio) | No custom ML/AI workloads |
| Flash Nodes (free for invited partners) | Smaller market presence |
| Open-source PSI matching | No data lakehouse capabilities |

**Pricing:** Enterprise custom. Flash Nodes free for invited partners.

---

### Common Customer Pain Points (2025-2026)

These are the top frustrations customers have with existing clean room solutions, based on industry research:

| Pain Point | % Citing | Opportunity for Your App |
|---|---|---|
| **Integration friction** -- clean rooms don't plug into existing workflows | 41% | Build activation connectors and workflow integration |
| **Cost barriers** -- implementation and licensing fees too high | 48% | Databricks Apps is included; no additional licensing |
| **Technical complexity** -- requires SQL/data science skills | 34% | **This is your app's primary value proposition** |
| **Difficulty driving actionability** -- insights hard to translate to actions | 39% | Build segment → activate workflow end-to-end |
| **Scaling challenges** -- performance degrades with more data/partners | 38% | Databricks serverless compute handles this |
| **Interoperability fragmentation** -- each retailer/publisher has different tech | varies | Delta Sharing + Federated Sharing addresses this |
| **Partner onboarding friction** -- requiring same platform | varies | Delta Sharing works across platforms |

### What Customers Want That Doesn't Exist Yet

1. **AI-native, natural-language query interfaces** -- LiveRamp is closest; most others lag
2. **Universal interoperability standards** -- IAB Tech Lab working on this
3. **True cross-cloud collaboration** -- Databricks Federated Sharing (preview) addresses this
4. **Pre-built measurement templates** that work consistently across partners
5. **Agentic AI for automated workflows** -- Optable is pioneering this
6. **Cheaper pricing for mid-market/SMB** -- Databricks Apps model could win here
7. **Deterministic cross-channel measurement** linking digital exposure to in-store purchases

---

## 4. Competitor Workflow Deep Dives

### How a Media Planner Uses LiveRamp Today (Step by Step)

1. **Login** to LiveRamp Data Collaboration platform via SSO
2. **Browse available collaborations** -- see which publishers/partners have shared clean rooms
3. **Open a collaboration** with a publisher (e.g., Hulu, Albertsons)
4. **Natural language audience builder**: type "women 25-44 who watch streaming content and have purchased organic groceries in the last 90 days"
5. AI generates a multi-source segment combining 1P CRM data + 2P publisher data + 3P enrichment
6. **Review match rate**: see how many of your customers are in the publisher's audience (matched via RampID)
7. **Run Quick Start template**: "Audience Overlap" shows Venn diagram of overlap, "Optimal Frequency" shows ideal impression cap
8. **Activate**: one-click push to DV360, The Trade Desk, Meta, programmatic DSPs
9. **Measure**: cross-media attribution dashboard shows which channels drove conversions
10. **Iterate**: adjust audience definition and re-run

**Total time from login to activation: ~30 minutes for a standard workflow.**

### How a Media Planner Uses Snowflake Clean Rooms Today

1. **Login** to Snowflake, navigate to Data Clean Rooms
2. **See available clean rooms** shared by data providers
3. **Select a clean room** and choose "Audience Overlap & Segmentation" template
4. **Configure analysis**: select match columns (email hash, device ID), choose up to 2 segmentation attributes
5. **Run analysis**: click "Run" -- overlap statistics appear showing match percentages
6. **View results**: bar charts breaking down overlap by selected attributes
7. **Define segment**: use form fields to create segment criteria from overlap results
8. **Activate**: share segment to the provider, consumer, or approved third party
9. **Custom analysis**: switch to "SQL Query" template for free-form queries
10. **Repeat** for other providers

**Total time: ~15-20 minutes for template-based analysis. Hours for custom SQL.**

### How a Media Planner Uses Databricks Clean Rooms Today

1. **Login** to Databricks workspace
2. **Navigate** to Catalog > gear icon > Clean Rooms
3. **Find or create** a clean room (requires knowing sharing identifiers)
4. **Add data assets** -- tables with appropriate permissions
5. **Write a notebook** in Python or SQL to define the audience overlap logic
6. **Submit notebook** for partner approval
7. **Wait** for partner to review and approve the notebook code
8. **Run** the approved notebook
9. **View** output tables (temporary, 30-day retention) in a separate notebook or BI tool
10. **Manually export** results or configure Delta Sharing for activation
11. If the analysis needs adjustment, **modify the notebook, re-submit for approval, wait, re-run**

**Total time: Hours to days, depending on partner approval cycles. Requires data engineering skills.**

**The gap is obvious.** LiveRamp: 30 minutes, no code. Snowflake: 15-20 minutes, no code. Databricks: hours to days, requires notebooks. Your app closes this gap.

---

## 5. Databricks Clean Rooms: Current Technical Capabilities

### APIs Available (Python SDK)

| SDK Property | Class | Purpose |
|---|---|---|
| `clean_rooms` | `CleanRoomsAPI` | Create, list, get, update, delete clean rooms |
| `clean_room_assets` | `CleanRoomAssetsAPI` | Manage shared tables, volumes, notebooks |
| `clean_room_asset_revisions` | `CleanRoomAssetRevisionsAPI` | Track asset versions |
| `clean_room_task_runs` | `CleanRoomTaskRunsAPI` | Execute and monitor notebook runs |
| `clean_room_auto_approval_rules` | `CleanRoomAutoApprovalRulesAPI` | Auto-approve notebooks from collaborators |

REST API: `docs.databricks.com/api/workspace/cleanrooms`

**Critical note from field guide:** "Anything you can do via the Clean Rooms UI can also be done via our API." This means a Databricks App can fully replace the native UI with a better one.

### Current Limitations

| Limitation | Impact on App Design |
|---|---|
| Max **10 collaborators** per clean room | App should surface this limit clearly |
| **Locked membership** -- no new collaborators after creation | App should warn at creation time |
| **Name is immutable** | App should validate naming before creation |
| Output tables **read-only**, **30-day retention** | App should handle output lifecycle |
| **Serverless compute** only (no DBFS, no Maven, no caching) | App notebooks must be serverless-compatible |
| Reviewers can update review **up to 9 times** per version | App should surface review status clearly |

### Recent Feature Additions (Post-GA)

- **GCP support** (June 2025) -- full multi-cloud
- **Privacy-centric identity resolution** with Epsilon, Deloitte, LiveRamp, Acxiom
- **Secure self-runs** -- collaborators can upload and run their own notebooks
- **Multi-party collaboration** beyond two-party
- **Advanced approval controls**
- **Federated Sharing** (Preview) -- query federation across clouds without data replication
- **HIPAA compliance** security profile support

### Delta Sharing for Activation

Delta Sharing enables a direct activation pathway that is unique to Databricks:

1. Build segments in Databricks (via app UI → notebook execution)
2. Share segments via Delta Sharing to activation partners (data never leaves Databricks)
3. Partners receive a governed, real-time view and activate (e.g., Magnite serves ads)
4. Results flow back to Databricks for closed-loop measurement

**Active activation partners via Delta Sharing:**
- **Magnite** -- CTV (99% coverage), online video, display
- **Hightouch** -- no-code activation across hundreds of destinations
- **Adstra** -- identity resolution via Conexa Identity Network
- **Audience Acuity** -- identity graph
- **LG Ad Solutions** -- ACR viewership data
- **SambaTV** -- audience targeting and measurement

---

## 6. Databricks Apps: Building the UI Layer

### Framework Options

| Framework | Type | Best For |
|---|---|---|
| **Streamlit** | Python | Rapid prototyping, data-centric UIs, fastest to build |
| **Dash** | Python | More customizable dashboards, Plotly integration |
| **Gradio** | Python | ML model interfaces |
| **React** | Node.js | Production-grade UIs, complex interactions |
| **Angular/Svelte** | Node.js | Enterprise frontend patterns |

**Recommendation for this app:** Start with **Streamlit** for Phase 1 (fastest time to demo), plan migration to **React** for production readiness if needed.

### Authentication Model

| Model | Mechanism | Use Case |
|---|---|---|
| **App Authorization** | Auto-provisioned service principal, M2M OAuth | System-level operations, shared resources |
| **User Authorization** (Public Preview) | User's access token forwarded via `x-forwarded-access-token` | Per-user data access, UC governance enforcement |

Apps must declare OAuth scopes (e.g., `sql`, `dashboards.genie`, `files.files`). The SDK's `WorkspaceClient` auto-detects credentials, giving access to all workspace APIs including Clean Rooms.

### Can Apps Call Clean Rooms API?

**Yes.** The Databricks Python SDK `WorkspaceClient` works in Apps with both app and user authorization. All 5 Clean Rooms API classes are accessible. The field guide confirms "anything you can do in Clean Rooms UI, you can also do via APIs."

### Deployment Model

- Containerized services on Databricks serverless compute
- Deployable via Declarative Automation Bundles (`databricks bundle`)
- Billed per hour of compute time while running
- App URL fixed at creation
- App users must belong to the same Databricks account
- State persistence via: Databricks tables, UC Volumes, Lakebase (PostgreSQL), or Workspace Files

---

## 7. Recommended Architecture

### General-Purpose Core + Vertical Templates

```
┌──────────────────────────────────────────────────────┐
│                  Databricks App UI                     │
│              (React or Streamlit)                      │
├──────────────────────────────────────────────────────┤
│                                                        │
│  ┌─────────────────────────────────────────────────┐  │
│  │           CORE PLATFORM (~60% of work)           │  │
│  │                                                   │  │
│  │  • Clean room lifecycle management                │  │
│  │  • Partner invitation & collaboration mgmt        │  │
│  │  • Data sharing configuration                     │  │
│  │  • Privacy controls (k-anon, output restrictions) │  │
│  │  • Notebook execution & monitoring                │  │
│  │  • Results visualization & export                 │  │
│  │  • RBAC & permissions                             │  │
│  │  • Audit trail & compliance                       │  │
│  └─────────────────────────────────────────────────┘  │
│                                                        │
│  ┌─────────────────┐ ┌──────────────┐ ┌────────────┐ │
│  │  ADTECH TEMPLATE │ │  HEALTHCARE  │ │    FSI     │ │
│  │  (Phase 1)       │ │  (Phase 3)   │ │  (Phase 4) │ │
│  │                   │ │              │ │            │ │
│  │ • Audience overlap│ │ • HIPAA ctrl │ │ • Fraud    │ │
│  │ • Reach/frequency │ │ • Trial match│ │   detection│ │
│  │ • ID resolution   │ │ • RWE design │ │ • AML      │ │
│  │ • DSP activation  │ │ • De-ID      │ │ • KYC      │ │
│  │ • Lookalike model │ │   validation │ │ • SAR      │ │
│  │ • Attribution     │ │              │ │   reporting│ │
│  └─────────────────┘ └──────────────┘ └────────────┘ │
│                                                        │
├──────────────────────────────────────────────────────┤
│              Databricks Platform Layer                  │
│                                                        │
│  Clean Rooms API  │  Unity Catalog  │  Delta Sharing   │
│  MLflow           │  Serverless     │  Lakebase        │
└──────────────────────────────────────────────────────┘
```

### Data Flow

```
[User defines audience in App UI]
    ↓ generates
[Parameterized Clean Room notebook]
    ↓ submitted via
[Clean Rooms API → partner approval workflow]
    ↓ executes on
[Serverless compute (isolated clean room plane)]
    ↓ reads from
[Delta Sharing tables (partner data)]
    ↓ writes to
[Output tables in Unity Catalog]
    ↓ visualized in
[App UI → overlap dashboard, reach/freq charts]
    ↓ optionally activated via
[Delta Sharing → Magnite/TTD/Hightouch/etc.]
```

---

## 8. Build Plan & Phasing

### Phase 1: Core Platform + Basic AdTech (Weeks 1-4)

**Goal:** Functional clean room UI that matches Snowflake's Audience Overlap template experience.

- Clean room creation wizard (guided flow vs. raw notebook)
- Partner management (invite, view status, manage permissions)
- Data asset configuration (select tables/columns to share)
- Pre-built "Audience Overlap" notebook template -- user selects match keys and segmentation attributes via UI, app generates and submits the notebook
- Results dashboard: overlap statistics, match rate, basic visualizations
- Privacy guardrails: k-anonymity threshold configuration

**Demo story:** "A media planner logs in, creates a clean room with a publisher, defines an audience overlap analysis with zero code, and sees match rates in 10 minutes."

### Phase 2: AdTech Power Features (Weeks 5-8)

**Goal:** Differentiate from Snowflake with Databricks' ML/AI advantages.

- Reach/frequency analysis dashboard
- Lookalike model integration (trigger MLflow model from UI, serve predictions)
- K-anonymity enforcement with configurable thresholds
- Delta Sharing activation flow to one destination (Magnite or Hightouch)
- Auto-approval rules configuration for trusted partners

**Demo story:** "After seeing the overlap, the planner expands the audience with a lookalike model, verifies privacy thresholds, and activates the segment to Magnite -- all from the app."

### Phase 3: Production Hardening (Weeks 9-12)

**Goal:** Make it deployable by customers into their own workspaces.

- Multi-partner management (manage multiple clean rooms from one dashboard)
- Scheduled/recurring analyses (Lakeflow Jobs integration)
- Export/reporting (PDF reports, scheduled email summaries)
- Error handling, retry logic, and status monitoring
- Documentation and deployment guide
- Marketplace listing preparation

### Phase 4+ (Future): Additional Vertical Templates

- Healthcare: HIPAA controls, clinical trial matching, RWE templates
- Financial Services: fraud detection collaboration, KYC, AML
- Retail/CPG: sales uplift, retail media ROAS

---

## 9. Sources

### Public Documentation & Blog Posts
- [Databricks Clean Rooms docs](https://docs.databricks.com/aws/en/clean-rooms/)
- [Databricks Clean Rooms GA blog (Feb 2025)](https://www.databricks.com/blog/databricks-clean-rooms-now-generally-available-aws-and-azure)
- [What's New in Databricks Clean Rooms (June 2025)](https://www.databricks.com/blog/whats-new-databricks-clean-rooms)
- [Top 10 Clean Rooms Questions Answered](https://www.databricks.com/blog/top-10-questions-you-asked-about-databricks-clean-rooms-answered)
- [Magnite + Databricks Partnership (Oct 2025)](https://www.databricks.com/blog/magnite-and-databricks-announce-new-partnership-transform-ad-data-activation)
- [Adstra + Clean Rooms blog](https://www.databricks.com/blog/marketing-cloud-and-adstra-deliver-identity-resolution-through-databricks-clean-rooms-secure)
- [Hightouch AIR on Databricks](https://www.databricks.com/blog/adaptive-identity-resolution-databricks-hightouch)
- [The Trade Desk + Databricks Partnership](https://www.databricks.com/blog/accelerating-secure-interoperable-identity-collaboration-trade-desk-and-databricks-partnership)
- [Databricks Apps docs](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/)
- [Databricks Clean Rooms API](https://docs.databricks.com/api/workspace/cleanrooms)
- [Rearc + Databricks Clean Rooms Case Study](https://www.rearc.io/case-studies/databricks-clean-rooms)

### Competitor Sources
- [LiveRamp Clean Room Architecture](https://liveramp.com/blog/liveramp-clean-room-architecture)
- [LiveRamp Acquires Habu](https://liveramp.com/blog/liveramp-habu-accelerate-data-collaboration)
- [Snowflake Data Clean Rooms docs](https://docs.snowflake.com/en/user-guide/cleanrooms/introduction)
- [Snowflake Clean Rooms April 2026 Updates](https://docs.snowflake.com/en/release-notes/2026/other/2026-04-02-dcr)
- [WPP Acquires InfoSum](https://www.infosum.com/blog/wpp-acquires-infosum)
- [Digiday: Inside WPP's $150M InfoSum Purchase](https://digiday.com/media-buying/inside-wpps-150-million-infosum-purchase/)
- [Decentriq: Data Clean Rooms Compared (2026)](https://www.decentriq.com/article/data-clean-rooms-compared)
- [Decentriq vs Databricks](https://www.decentriq.com/article/decentriq-vs-databricks-clean-rooms)
- [AWS Clean Rooms](https://aws.amazon.com/clean-rooms/)
- [AWS Clean Rooms Pricing](https://aws.amazon.com/clean-rooms/pricing/)
- [Google Ads Data Hub](https://developers.google.com/ads-data-hub)
- [Google PAIR](https://support.google.com/admanager/answer/15067908)
- [AppsFlyer Data Clean Room](https://www.appsflyer.com/products/data-collaboration/data-clean-room/)
- [Optable Platform](https://www.optable.co)
- [Optable + PubMatic AgenticOS](https://ppc.land/optables-audience-agent-plugs-into-pubmatic-agenticos-for-privacy-safe-ad-buying/)

### Market Research
- [Data Clean Room Market Report 2034 ($3.2B → $18.6B)](https://marketintelo.com/report/data-clean-room-market)
- [Clean-Room Ad Measurement Market 2033](https://dataintelo.com/report/clean-room-ad-measurement-market)
- [Data Clean Room for Advertising Market](https://dataintelo.com/report/data-clean-room-for-advertising-market)
- [IDC MarketScape: Data Clean Room Technology 2025](https://my.idc.com/getdoc.jsp?containerId=US52035525)
- [IDC MarketScape: Data Clean Room for Advertising 2025](https://my.idc.com/getdoc.jsp?containerId=US52035625)
- [Skai: Data Clean Rooms in Retail Media 2025](https://skai.io/blog/data-clean-rooms-in-retail-media/)
- [EMARKETER: Clean Rooms, Curation, AI -- AdTech Trends 2026](https://www.emarketer.com/content/clean-rooms--curation--ai-emerge-adtech-s-biggest-trends-of-2026)

### Internal Resources (Databricks Employees Only)
- [Codeless Clean Rooms spec](https://databricks.atlassian.net/wiki/spaces/UN/pages/5140808279)
- [Clean Room Template in Marketplace spec](https://databricks.atlassian.net/wiki/spaces/UN/pages/5143167840)
- [Clean Rooms Field Guide (go/cleanrooms/fieldguide)](https://docs.google.com/document/d/15B3yrNubBqLjXJXKJy5X64GK6-MCEG4JQBnJTrb3bdY)
- [Clean Rooms Overview (go/cleanroom/overview)](https://docs.google.com/document/d/1aZiuCmr4v8yQ97NHKUuM8_Yzra1UokSVfcLIUR2Jqag)
- [Clean Rooms Battlecard](https://docs.google.com/presentation/d/19B1W0KeTPl88zYQlrknSQmYEgThttwxwTqNpXV6SPws)
- [App UI for Business Users deck](https://docs.google.com/presentation/d/1WB5MwFhaPLO5m1Z3P627oYyTV11EfBpB6AeMR6h6t50)
- [Q1 FY27 Roadmap Baseline (go/baseline)](https://docs.google.com/document/d/1vL-8fu65LHY6P_VSj3kiYZMNW6OI_MLT0mzt8Okvuwg)
- [Identity Resolution Launch Tracker](https://docs.google.com/document/d/1CrXIzHBVzN_0qrjCz0wrh-Nn8pNUM2TpY7GiwszJQk4)
- [Clean Rooms Demo Scripts](https://docs.google.com/document/d/1nlqQ-WSlHsrMtU8_IT26y24SRk8-lrMXhU2QzorqIWQ)
- [CES 2026 Event Report](https://docs.google.com/document/d/111SWMTYPKu-9EPya0YrZMzZ3ZIGA7sTYBO3oW0KiwEU)
- [Affinity Solutions Architecture](https://docs.google.com/presentation/d/1WdWjoSWbfAvE9suG3B5B1RTK-7tMmBjsS1tJE4J45OM)
