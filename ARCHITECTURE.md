# Clean Room UI App: Architecture & Technical Design

**Date:** 2026-04-13
**Purpose:** Technical architecture for a production-ready, AI-native Clean Room UI Databricks App
**Key Design Principles:** General-purpose core, AdTech-first vertical, AI-native, partner-integrated

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Technology Stack](#2-technology-stack)
3. [LiveRamp Capability Analysis: Build vs. Integrate](#3-liveramp-capability-analysis-build-vs-integrate)
4. [AI-Native Architecture](#4-ai-native-architecture)
5. [Data Connections & Activation](#5-data-connections--activation)
6. [Delta Sharing vs. Clean Rooms: Two-Tier Collaboration](#6-delta-sharing-vs-clean-rooms-two-tier-collaboration)
7. [Data Model & Storage Architecture](#7-data-model--storage-architecture)
8. [Component Deep Dives](#8-component-deep-dives)
9. [Build Phases](#9-build-phases)
10. [Open Questions & Risks](#10-open-questions--risks)

---

## 1. Architecture Overview

### High-Level System Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DATABRICKS APP (React + FastAPI)                       │
│                                                                               │
│  ┌──────────────┐  ┌──────────────────┐  ┌────────────────────────────────┐  │
│  │  Clean Room   │  │  Delta Sharing   │  │      AI Layer                  │  │
│  │  Manager      │  │  Manager         │  │                                │  │
│  │              │  │                  │  │  ┌──────────┐ ┌─────────────┐  │  │
│  │ • Create     │  │ • Create shares  │  │  │ Genie    │ │ NL Audience │  │  │
│  │ • Collaborate│  │ • Manage access  │  │  │ Agent    │ │ Builder     │  │  │
│  │ • Run        │  │ • Monitor        │  │  │ (NL→SQL) │ │ Agent       │  │  │
│  │ • Approve    │  │ • Activate       │  │  └──────────┘ └─────────────┘  │  │
│  └──────┬───────┘  └───────┬──────────┘  │  ┌──────────┐ ┌─────────────┐  │  │
│         │                  │             │  │ Privacy  │ │ Knowledge   │  │  │
│         │                  │             │  │ Advisor  │ │ Assistant   │  │  │
│         │                  │             │  │ Agent    │ │ (RAG)       │  │  │
│         │                  │             │  └──────────┘ └─────────────┘  │  │
│         │                  │             └────────────────┬───────────────┘  │
│         │                  │                              │                   │
├─────────┼──────────────────┼──────────────────────────────┼───────────────────┤
│         │           PLATFORM LAYER                        │                   │
│         │                                                 │                   │
│  ┌──────▼───────┐  ┌──────▼──────────┐  ┌───────────────▼────────────────┐  │
│  │ Clean Rooms  │  │ Delta Sharing   │  │  Mosaic AI                     │  │
│  │ API          │  │ API             │  │                                │  │
│  │ (5 classes)  │  │ (Shares, Recip) │  │  • Foundation Model API        │  │
│  └──────┬───────┘  └───────┬─────────┘  │  • Genie Conversation API      │  │
│         │                  │            │  • Agent Framework (GA)         │  │
│         │                  │            │  • Vector Search                │  │
│  ┌──────▼──────────────────▼─────────┐  │  • MLflow 3                    │  │
│  │       Unity Catalog               │  └────────────────────────────────┘  │
│  │  (Governance, RBAC, Lineage)      │                                      │
│  └──────┬────────────────────────────┘                                      │
│         │                                                                    │
│  ┌──────▼──────────┐  ┌──────────────────┐  ┌─────────────────────────────┐ │
│  │  Lakebase       │  │  Delta Lake       │  │  Serverless Compute         │ │
│  │  (App State)    │  │  (Bulk Data)      │  │  (Clean Room Execution)     │ │
│  │                 │  │                   │  │                             │ │
│  │  • Workflows    │◄─┤  • Segments       │  │  • Isolated plane           │ │
│  │  • User prefs   │──►  • CR outputs     │  │  • Multi-party notebooks    │ │
│  │  • Audit trail  │  │  • ML features    │  │  • K-anonymity enforcement  │ │
│  │  • Permissions  │  │  • History        │  │                             │ │
│  └─────────────────┘  └──────────────────┘  └─────────────────────────────┘ │
│                                                                               │
├───────────────────────────────────────────────────────────────────────────────┤
│                        EXTERNAL CONNECTIONS                                   │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │  IDENTITY RESOLUTION (Integrate, Don't Replicate)                      │ │
│  │  LiveRamp RampID │ TTD UID2 │ Epsilon CORE ID │ Acxiom Real ID        │ │
│  │  Hightouch AIR   │ Adstra Conexa                                      │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │  ACTIVATION DESTINATIONS                                               │ │
│  │                                                                         │ │
│  │  Tier 1 (Native):  Magnite (Delta Sharing) │ Meta CAPI (Accelerator)  │ │
│  │  Tier 2 (Partner): Hightouch (250+ dests) │ LiveRamp (500+ dests)     │ │
│  │  Tier 3 (Direct):  TTD API │ Google Data Manager API │ TikTok │ DV360 │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │  DATA INGESTION                                                        │ │
│  │  Lakeflow Connect: Salesforce │ Google Ads │ Meta Ads │ HubSpot        │ │
│  │  Delta Sharing Inbound: Partner data │ Marketplace listings            │ │
│  │  Marketplace: Epsilon CDP │ Magnite │ SambaTV │ Acxiom │ IAS          │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Frontend** | React (Vite) | Production-grade UI, complex interactions, component ecosystem. Databricks has an official React+Vite Apps tutorial. |
| **Backend API** | FastAPI (Python) | Lightweight, async, OpenAPI auto-docs. Same language as Databricks SDK. |
| **App State DB** | Lakebase (PostgreSQL 17) | GA on AWS/Azure. Sub-10ms latency. First-class Apps integration with auto-provisioned service principal. OAuth token rotation built-in. |
| **Bulk Data** | Delta Lake + Unity Catalog | Clean room outputs, audience segments, ML features. Full governance, lineage, RBAC. |
| **AI Orchestration** | Mosaic AI Agent Framework (GA) + OpenAI SDK | Multi-agent architecture. OpenAI-compatible API on Databricks endpoints. Function calling for tool use. |
| **NL-to-SQL** | Genie Conversation API (Public Preview) | Curated spaces on clean room output tables. 30-table cap per space. ~5 questions/min/workspace. |
| **ML Models** | MLflow 3 + Model Serving | Lookalike modeling, propensity scoring. Pay-per-token or provisioned throughput. |
| **Vector Search** | Mosaic AI Vector Search (GA) | RAG for documentation, privacy guidelines, partner catalogs. Hybrid keyword + vector search. |
| **Identity Resolution** | Partner APIs (LiveRamp, UID2, Epsilon) | Integrate, don't replicate. Call via Clean Rooms or direct API. |
| **Activation** | Hightouch (primary) + Delta Sharing (Magnite) + Direct APIs | 250+ destinations via Hightouch. Native Delta Sharing for Magnite. Direct API for TTD, Meta CAPI. |
| **Ingestion** | Lakeflow Connect + Delta Sharing Inbound + Marketplace | Salesforce, Google Ads, Meta Ads, HubSpot connectors. Partner data via Delta Sharing. |
| **Deployment** | Databricks Asset Bundles (`databricks.yml`) | Infrastructure-as-code. CI/CD ready. Declares App, Lakebase, Genie spaces, serving endpoints. |

---

## 3. LiveRamp Capability Analysis: Build vs. Integrate

### Strategic Framework: "Surround and Squeeze"

LiveRamp is both a partner and a competitor. The strategy: **deeply integrate with LiveRamp's irreplaceable assets (identity graph, activation network) while building natively everything above them** (UI, orchestration, measurement, AI). Over time, this concentrates LiveRamp's role to identity resolution and long-tail activation -- still valuable, but a shrinking share of the overall value chain.

### Detailed Build vs. Integrate Matrix

#### INTEGRATE -- LiveRamp's Proprietary Moats

| Capability | Why It Can't Be Replicated | Integration Approach |
|---|---|---|
| **RampID (Identity Graph)** | 250M+ US individuals, 40+ countries, built over 10+ years on bilateral data agreements with hundreds of data owners. Network effect moat. Deterministic matching with industry-leading match rates (40-70% digital). | Use `LiveRamp Embedded Identity in Databricks` for in-workspace resolution. Offer RampID as a first-class join key. Call via Clean Rooms for privacy-safe resolution. |
| **Activation Network (500+ destinations)** | Each integration = bilateral business deal + technical API + ongoing maintenance. Walled gardens (Meta, Google, Amazon) require specific partnerships. Identity translation tables map RampID to each platform's proprietary ID namespace. | Use Hightouch (250+ destinations, ISV Partner of Year) as primary activation bridge. Use LiveRamp for long-tail destinations Hightouch doesn't cover. Build direct API connectors for top 5-10 destinations over time. |
| **ATS (Authenticated Traffic Solution)** | Publisher-side infrastructure adopted across thousands of publishers. Supply-side network effect. | No need to replicate -- this feeds the identity graph that Databricks accesses through the integration. |
| **Data Marketplace (200+ providers)** | Network of data sellers with contractual/technical integrations. Data providers won't replicate across many platforms. | Surface LiveRamp marketplace segments via Delta Sharing. Complement with Databricks Marketplace (different data types: ML features, operational data, IoT). |

#### BUILD -- Databricks Has Structural Advantages

| Capability | Why Databricks Builds Better | Implementation in This App |
|---|---|---|
| **Clean Room Orchestration UI** | Databricks owns the compute layer (the hard part). LiveRamp/Habu's value was the orchestration UX, not the compute. | This app IS the orchestration UI. No-code clean room creation, collaboration, execution, and results. |
| **AI-Powered Audience Builder** | Databricks has superior AI/ML infrastructure (MLflow, Foundation Models, Genie). LiveRamp's NL audience builder queries a segment taxonomy; Databricks can query the customer's actual first-party data. | Multi-agent NL audience builder using Genie (NL→SQL on actual data) + Agent Framework (tool-calling for Clean Rooms API). |
| **Measurement & Attribution** | Fundamentally data engineering + ML workloads. Incrementality, MTA, MMM are well-understood statistical methods that run best on Spark. | Pre-built measurement templates as parameterized notebooks. MLflow for model management. Genie for ad-hoc measurement queries. |
| **Lookalike / Predictive Audiences** | Standard ML: propensity models, embedding similarity. Databricks has the full ML stack (Feature Store, AutoML, MLflow, Model Serving). | Train lookalike models on clean room overlap data. Register in UC via MLflow. Serve via Model Serving for real-time scoring. Trigger from app UI. |
| **Privacy & Governance** | Unity Catalog already has row/column-level security, lineage, audit. Extending with privacy controls (k-anonymity, differential privacy) is incremental. | Built into the app: configurable k-anonymity thresholds, privacy budget tracking, automated output validation before release. |
| **Data Onboarding / Ingestion** | Databricks handles massive-scale ingestion. AdTech-specific piece (PII hashing, normalization) is straightforward. | PII normalization + hashing utilities in the onboarding flow. Lakeflow Connect for SaaS sources. Delta Sharing for partner data. |

#### GRAY ZONE -- Strategic Choices

| Capability | Short Term | Long Term |
|---|---|---|
| **Identity Resolution (Own Graph)** | Integrate with LiveRamp, UID2, Epsilon, Acxiom. The cold-start problem is severe -- 5-10 years to build a comparable graph. | Explore federated, privacy-preserving identity resolution where Databricks facilitates matching without centrally holding the graph. Confidential computing + MPC could enable this. |
| **Direct Activation (Top Destinations)** | Use Hightouch and LiveRamp as activation bridges. | Build direct API connectors for top 5-10 destinations (TTD, Meta CAPI, Google Data Manager API, Magnite). Reduces per-activation cost and partner dependency. |
| **Data Marketplace (AdTech Segments)** | Databricks Marketplace already has Epsilon, Acxiom, Magnite, SambaTV, IAS. | Expand Marketplace with more adtech data providers. Position as "raw data + features" (complementary to LiveRamp's "pre-built segments"). |

### What This Means for App Architecture

The app should have a **pluggable identity resolution layer**:
```
[App UI: "Resolve Identities"]
        │
        ├── LiveRamp RampID (via Embedded Identity or Clean Rooms)
        ├── TTD UID2 (via Clean Rooms identity_map_v3 notebook)
        ├── Epsilon CORE ID (via Marketplace + Clean Rooms)
        ├── Acxiom Real ID (via Marketplace + Delta Sharing)
        ├── Hightouch AIR (in-warehouse, via API)
        └── [Future: Databricks-native federated resolution]
```

The user picks their identity provider in the app; the app calls the appropriate API. The app owns the UX, the identity provider owns the graph.

---

## 4. AI-Native Architecture

### Multi-Agent Design

The app uses a **multi-agent orchestrator** pattern (Mosaic AI Agent Framework, GA). The orchestrator routes user requests to specialized sub-agents:

```
┌──────────────────────────────────────────────────────┐
│              ORCHESTRATOR AGENT                        │
│       (OpenAI Agents SDK on Databricks Apps)          │
│                                                        │
│  Receives NL input, classifies intent, routes to:     │
│                                                        │
│  ┌────────────┐ ┌────────────┐ ┌────────────────────┐ │
│  │  GENIE     │ │  CLEAN     │ │  KNOWLEDGE         │ │
│  │  AGENT     │ │  ROOM      │ │  ASSISTANT         │ │
│  │            │ │  AGENT     │ │                    │ │
│  │ NL → SQL   │ │ Manages    │ │  RAG over docs,   │ │
│  │ on CR      │ │ CR life-   │ │  privacy guides,  │ │
│  │ output     │ │ cycle via  │ │  partner catalogs │ │
│  │ tables     │ │ REST API   │ │                    │ │
│  └─────┬──────┘ └─────┬──────┘ └─────────┬──────────┘ │
│        │              │                   │             │
│  ┌─────▼──────┐ ┌─────▼──────┐ ┌─────────▼──────────┐ │
│  │ AUDIENCE   │ │ PRIVACY    │ │ ACTIVATION         │ │
│  │ BUILDER    │ │ ADVISOR    │ │ AGENT              │ │
│  │ AGENT      │ │ AGENT      │ │                    │ │
│  │            │ │            │ │ Routes to:         │ │
│  │ Translates │ │ Recommends │ │ • Hightouch API    │ │
│  │ NL to      │ │ k-anon     │ │ • Delta Sharing    │ │
│  │ segment    │ │ thresholds,│ │ • Direct APIs      │ │
│  │ definitions│ │ validates  │ │   (TTD, Meta, etc) │ │
│  │ + triggers │ │ outputs,   │ │                    │ │
│  │ CR runs    │ │ flags risks│ │                    │ │
│  └────────────┘ └────────────┘ └────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

### Agent Specifications

#### 1. Orchestrator Agent
- **Framework:** OpenAI Agents SDK running in Databricks App
- **Model:** Claude Sonnet 4.6 or GPT-5.4 mini (via Foundation Model API, pay-per-token)
- **Role:** Intent classification, context management, agent routing
- **Tools:** Handoff tools to each sub-agent
- **Config:** Declared in `databricks.yml` with `SUBAGENTS` list in `agent_server/agent.py`

#### 2. Genie Agent (NL → SQL on Clean Room Data)
- **Backend:** Genie Conversation API (Public Preview)
- **Setup:** Create Genie spaces curated on clean room output tables (up to 30 tables per space)
- **Capabilities:** Users ask "What's the overlap rate between our customers and Partner X's audience in the 25-34 demo?" → Genie generates SQL, executes, returns results with explanation
- **Limitations:** 5 questions/min/workspace, 5K rows per result, requires output tables materialized in UC
- **Enhancement:** Curate with sample SQL snippets (up to 200), column descriptions, and join relationships for accuracy

#### 3. Clean Room Agent
- **Framework:** Mosaic AI Agent Framework with function-calling tools
- **Tools (UC Functions or MCP):**
  - `create_clean_room(name, cloud, region, collaborators[], network_policy)`
  - `add_data_assets(clean_room_id, tables[], aliases[])`
  - `add_notebook(clean_room_id, notebook_path, runner)`
  - `approve_notebook(clean_room_id, notebook_id)`
  - `run_notebook(clean_room_id, notebook_id)`
  - `get_run_status(clean_room_id, run_id)`
  - `list_output_tables(clean_room_id)`
- **Calls:** Databricks Python SDK `WorkspaceClient.clean_rooms.*`

#### 4. Audience Builder Agent
- **Role:** Translates natural language audience definitions into parameterized clean room notebooks
- **Flow:**
  1. User: "Find women 25-44 who shop organic and overlap with Magnite's streaming audience"
  2. Agent identifies: target attributes (gender, age, purchase behavior), partner (Magnite), analysis type (overlap)
  3. Agent selects/generates parameterized notebook template
  4. Agent calls Clean Room Agent to submit + run
  5. Results returned to Genie Agent for NL interpretation
- **Model:** Claude Sonnet 4.6 with function calling (tool_choice: auto)

#### 5. Privacy Advisor Agent
- **Role:** Recommends k-anonymity thresholds, validates outputs before release, flags re-identification risks
- **Tools:**
  - `analyze_result_cardinality(table)` → checks minimum cell sizes
  - `recommend_threshold(data_profile, regulation)` → suggests k-anonymity/DP params
  - `validate_output(table, privacy_policy)` → pass/fail before sharing results
- **RAG Backend:** Vector Search index over privacy regulations (CCPA, GDPR, HIPAA), industry guidelines, and internal policies

#### 6. Knowledge Assistant (RAG)
- **Backend:** Mosaic AI Vector Search (GA) + Foundation Model API
- **Index Contents:** Clean room documentation, partner integration guides, privacy regulations, internal playbooks, Databricks docs
- **Use Cases:** "How do I set up a UID2 clean room?" → retrieves relevant doc chunks → generates step-by-step answer
- **Architecture:** Delta Sync index auto-updated from a UC table of documentation chunks

#### 7. Activation Agent
- **Role:** Routes audience segments to activation destinations
- **Tools:**
  - `activate_via_hightouch(segment_table, destination, config)` → calls Hightouch API
  - `activate_via_delta_sharing(segment_table, recipient)` → creates/updates Delta share
  - `activate_via_ttd(segment_table, uid2_mapping)` → pushes to TTD via UID2
  - `activate_via_meta_capi(segment_table, event_config)` → sends conversion events
- **Decision Logic:** Recommends activation path based on destination, data type, and privacy requirements

### AI Summary: What's GA vs. Preview

| Component | Status | Risk for Production App |
|---|---|---|
| Mosaic AI Agent Framework | **GA** | Low |
| Foundation Model API (pay-per-token) | **GA** | Low |
| Model Serving (OpenAI SDK) | **GA** | Low |
| Function Calling | **Public Preview** | Medium -- single-turn optimized, 32 function cap |
| Genie Space Management APIs | **GA** | Low |
| Genie Conversation API | **Public Preview** | Medium -- 5 qpm limit, accuracy depends on curation |
| Vector Search | **GA** | Low |
| MLflow 3 | **GA** | Low |
| Agent Bricks | **Preview** | High -- too early for production |

---

## 5. Data Connections & Activation

### Identity Resolution Connections

| Provider | Integration Method | What It Provides | Status |
|---|---|---|---|
| **TTD UID2** | Clean Rooms `identity_map_v3` notebook | DII → raw UID2 mapping. Input: hashed email/phone. Output: UID2 + rotation tracking. | GA (v3; v2 deprecated June 2026) |
| **LiveRamp RampID** | Embedded Identity in Databricks | PII → RampID resolution inside workspace. 44% more matches than HEM-to-HEM. | Limited Availability (invite-only) |
| **LiveRamp (via Clean Rooms)** | Clean Room with RampID as join key | Privacy-safe identity resolution. Zero-copy across clouds. | GA |
| **Epsilon CORE ID** | Marketplace listing + Clean Rooms | 200M+ US consumers. Migrated entire platform to Databricks. | GA |
| **Acxiom Real ID** | Marketplace listing + Delta Sharing | Identity resolution, data hygiene, audience creation. | GA |
| **Hightouch AIR** | In-warehouse via API | AI-powered deterministic + probabilistic matching. Runs inside Databricks. | GA (July 2025) |
| **Adstra Conexa** | Databricks Clean Rooms | Privacy-first identity network. 365+ new addressable audiences. | GA (Feb 2026) |

### Activation Destinations (3-Tier Architecture)

#### Tier 1: Native / Direct (Build First)
| Destination | Method | Technical Details |
|---|---|---|
| **Magnite** | Delta Sharing | Access Audience Suite on Marketplace. Zero-copy. CTV 99% coverage, omnichannel 97%. |
| **Meta** | Conversions API accelerator | Marketplace listing (March 2026). Server-side conversion signals from Lakehouse. |
| **The Trade Desk** | UID2 via Clean Rooms → TTD API | Generate UID2s in clean room, activate via TTD's programmatic platform. Or use Hightouch ID Express for one-click UID2 activation. |

#### Tier 2: Partner-Mediated (Primary Activation Layer)
| Partner | Destinations | Method |
|---|---|---|
| **Hightouch** | 250+ (Google, Meta, TTD, TikTok, Snap, Amazon, all major DSPs, CRMs, marketing tools) | Reverse ETL via Databricks Partner Connect (OAuth). SQL/dbt/Python syncs. Near-real-time and batch. AI Decisioning for channel optimization. **2025 Databricks Retail ISV Partner of the Year.** |
| **LiveRamp** | 500+ (all walled gardens, CTV, retail media networks) | Via RampID activation network. Identity translation to each platform's ID namespace. |
| **Census** | 200+ (similar to Hightouch) | Warehouse-native reverse ETL. Alternative to Hightouch. |

#### Tier 3: Direct APIs (Build Over Time)
| Destination | API | Status |
|---|---|---|
| **Google Ads / DV360** | Data Manager API (replaced Customer Match API April 2026) | OAuth 2.0, 100K req/day, 10K members/req, Confidential Matching |
| **TikTok** | Audience Management API | Custom integration needed |
| **Amazon AMC** | Via LiveRamp bridge or AWS intermediary | No direct native integration |
| **Snap** | Marketing API | Via Hightouch or direct |

### Data Ingestion Sources

| Source | Connector | Status |
|---|---|---|
| **Salesforce** | Lakeflow Connect | **GA** |
| **Google Analytics** | Lakeflow Connect | **GA** |
| **Google Ads** | Lakeflow Connect | Beta |
| **Meta Ads** | Lakeflow Connect | Beta (AWS) |
| **HubSpot** | Lakeflow Connect | Beta |
| **TikTok Ads** | Lakeflow Connect | Beta (AWS/Azure) |
| **ServiceNow** | Lakeflow Connect | **GA** |
| **Partner Data** | Delta Sharing Inbound | **GA** |
| **Marketplace Data** | Databricks Marketplace | **GA** |
| **Adobe** | Federated Audience Composition | **GA** |

**Free tier:** 100 free DBUs/day per workspace for Lakeflow Connect (~100M records/day).

---

## 6. Delta Sharing vs. Clean Rooms: Two-Tier Collaboration

### Yes, Including Both in the App Makes Sense

The app should offer **two collaboration modes** mapped to real customer workflows:

| Dimension | Delta Sharing | Clean Rooms |
|---|---|---|
| **Privacy level** | Governed access -- recipients see rows | Privacy-isolated -- raw data never exposed |
| **Compute** | Recipient's own environment | Isolated Databricks serverless |
| **Code approval** | N/A | Multi-party notebook approval |
| **Output control** | Full table/view access | Only approved aggregated outputs |
| **Latency** | Immediate (live view) | Minutes (notebook execution cycle) |
| **Best for** | Data distribution, reference data, activation feeds, low-sensitivity sharing | Audience overlap, identity resolution, regulated workflows, competitive data |
| **Example** | Share an audience segment with Magnite for activation | Run overlap analysis between your CRM and a publisher's audience |

### User-Facing Decision Flow in the App

```
[User: "I want to share data with Partner X"]
        │
        ▼
[App: "What type of collaboration?"]
        │
        ├── "Share data for partner to analyze"
        │     → Delta Sharing flow
        │     → Create/update share, add tables, grant access
        │     → Partner gets live read-only view
        │
        ├── "Analyze combined data without exposing it"
        │     → Clean Room flow
        │     → Create CR, add assets, define notebook, approve, run
        │     → Only approved outputs shared
        │
        └── "Both -- share some data directly, analyze other data privately"
              → Hybrid: Delta Sharing for reference data + Clean Room for sensitive analysis
```

### Both Are Fully Programmable

**Delta Sharing API:**
```python
w = WorkspaceClient()
# Create share
w.shares.create(name="partner_x_segments", comment="Audience segments for activation")
# Add table
w.shares.update(name="partner_x_segments", updates=[
    SharedDataObjectUpdate(action=SharedDataObjectUpdateAction.ADD,
                           data_object=SharedDataObject(name="catalog.schema.segment_table"))
])
# Create recipient
w.recipients.create(name="partner_x", authentication_type=AuthenticationType.DATABRICKS)
# Grant access
w.grants.update(securable_type=SecurableType.SHARE, full_name="partner_x_segments",
                changes=[PermissionsChange(add=[Privilege.SELECT], principal="partner_x")])
```

**Clean Rooms API:**
```python
w = WorkspaceClient()
# Create clean room
cr = w.clean_rooms.create(name="overlap_analysis_partner_x",
                          cloud="aws", region="us-east-1",
                          collaborators=[...])
# Add data assets
w.clean_room_assets.create(clean_room_name=cr.name, asset=CleanRoomAssetForeignTable(...))
# Add notebook
w.clean_room_assets.create(clean_room_name=cr.name, asset=CleanRoomAssetNotebook(...))
# Run
run = w.clean_room_task_runs.create(clean_room_name=cr.name, notebook_name="overlap_analysis")
```

---

## 7. Data Model & Storage Architecture

### Lakebase Schema (App State -- OLTP)

```sql
-- Core entities
CREATE TABLE clean_room_configs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    databricks_cr_name TEXT,           -- maps to Databricks Clean Room name
    description TEXT,
    collaboration_type TEXT NOT NULL,   -- 'clean_room' | 'delta_sharing' | 'hybrid'
    status TEXT NOT NULL DEFAULT 'draft', -- draft|active|completed|archived
    created_by TEXT NOT NULL,
    config JSONB NOT NULL DEFAULT '{}', -- flexible config (privacy thresholds, templates, etc.)
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE collaborators (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    clean_room_config_id UUID REFERENCES clean_room_configs(id),
    organization_name TEXT NOT NULL,
    sharing_identifier TEXT,
    role TEXT NOT NULL,                -- 'creator' | 'collaborator' | 'viewer'
    approval_status TEXT DEFAULT 'pending',
    invited_at TIMESTAMPTZ DEFAULT now(),
    responded_at TIMESTAMPTZ
);

CREATE TABLE data_assets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    clean_room_config_id UUID REFERENCES clean_room_configs(id),
    asset_type TEXT NOT NULL,          -- 'table' | 'volume' | 'notebook' | 'view'
    catalog_name TEXT,
    schema_name TEXT,
    table_name TEXT,
    alias TEXT,
    owner_org TEXT NOT NULL,
    sharing_method TEXT NOT NULL,      -- 'clean_room' | 'delta_sharing'
    config JSONB DEFAULT '{}'
);

-- AI & workflow
CREATE TABLE audience_definitions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    clean_room_config_id UUID REFERENCES clean_room_configs(id),
    name TEXT NOT NULL,
    natural_language_query TEXT,       -- user's original NL input
    generated_sql TEXT,                -- SQL generated by AI
    parameters JSONB DEFAULT '{}',    -- segment criteria
    status TEXT DEFAULT 'draft',
    created_by TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE analysis_runs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    clean_room_config_id UUID REFERENCES clean_room_configs(id),
    audience_definition_id UUID REFERENCES audience_definitions(id),
    databricks_run_id TEXT,           -- maps to Clean Room task run ID
    notebook_name TEXT,
    status TEXT NOT NULL,             -- 'pending_approval'|'approved'|'running'|'completed'|'failed'
    output_table TEXT,                -- UC table path for results
    privacy_validation JSONB,         -- k-anon check results, DP budget used
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    metrics JSONB                     -- overlap rate, match count, etc.
);

CREATE TABLE activation_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    analysis_run_id UUID REFERENCES analysis_runs(id),
    destination TEXT NOT NULL,         -- 'magnite' | 'hightouch' | 'ttd' | 'meta_capi' | etc.
    destination_config JSONB NOT NULL,
    segment_table TEXT NOT NULL,       -- UC table to activate
    status TEXT DEFAULT 'pending',
    records_sent INTEGER,
    match_rate NUMERIC(5,4),
    activated_at TIMESTAMPTZ
);

-- Audit
CREATE TABLE audit_log (
    id BIGSERIAL PRIMARY KEY,
    user_id TEXT NOT NULL,
    action TEXT NOT NULL,
    entity_type TEXT NOT NULL,
    entity_id UUID,
    details JSONB,
    ip_address INET,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Notifications
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id TEXT NOT NULL,
    type TEXT NOT NULL,                -- 'approval_requested' | 'run_completed' | 'privacy_alert'
    title TEXT NOT NULL,
    body TEXT,
    read BOOLEAN DEFAULT FALSE,
    entity_type TEXT,
    entity_id UUID,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

### Delta Lake Tables (Bulk Data -- OLAP)

| Table | Purpose | Sync Direction |
|---|---|---|
| `audiences.segments` | Materialized audience segments (millions of rows) | Delta Lake native |
| `audiences.overlap_results` | Clean room overlap analysis outputs | Written by CR notebooks |
| `audiences.match_rates` | Historical match rate tracking | Written by CR notebooks → synced to Lakebase via Synced Tables for dashboard |
| `ml.lookalike_features` | Feature tables for lookalike modeling | Delta Lake native (Feature Store) |
| `ml.lookalike_scores` | Scored audience with propensity scores | Written by Model Serving |
| `audit.cr_history` | Full audit trail synced from Lakebase | Lakebase → Delta via Lakehouse Sync (CDC) |

### Bidirectional Sync Pattern

```
Lakebase                          Delta Lake
────────                          ──────────
                  Lakehouse Sync (CDC)
audit_log ───────────────────────► lb_audit_log_history
clean_room_configs ──────────────► lb_clean_room_configs_history
                                   (SCD Type 2, immutable history)

                  Synced Tables (Reverse ETL)
overlap_results ◄────────────────── audiences.overlap_results
match_rates     ◄────────────────── audiences.match_rates
                                    (~1,200 rows/sec/CU continuous)
```

---

## 8. Component Deep Dives

### 8.1 Lakebase Integration

**Connection Pattern (from Databricks App):**

```python
# app/db.py
from databricks.sdk import WorkspaceClient
from sqlalchemy import create_engine, event
import os

w = WorkspaceClient()

PGHOST = os.environ["PGHOST"]
PGUSER = os.environ["PGUSER"]
PGDATABASE = os.environ.get("PGDATABASE", "clean_room_app")

engine = create_engine(
    f"postgresql+psycopg2://{PGUSER}:@{PGHOST}:5432/{PGDATABASE}?sslmode=require",
    pool_pre_ping=True,
    pool_size=5,
    max_overflow=10
)

@event.listens_for(engine, "do_connect")
def provide_token(dialect, conn_rec, cargs, cparams):
    cparams["password"] = w.postgres.generate_database_credential(
        endpoint=PGHOST
    ).token
```

**Declared in `databricks.yml`:**
```yaml
resources:
  apps:
    clean_room_ui:
      name: "clean-room-ui"
      description: "Privacy-Safe Audience Builder"
      resources:
        - name: lakebase-backend
          postgres_database:
            database_name: clean_room_app
            permission: READ_WRITE
```

**Performance:** Sub-10ms for typical OLTP queries. 1,500-1,880 TPS. Scale-to-zero reduces costs. Buffer cache hit rate >99% for well-tuned workloads.

### 8.2 Genie Integration

**Creating a Curated Genie Space for Clean Room Outputs:**

```python
# Programmatically create Genie space for clean room results
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

space = w.genie.create_space(
    title="Clean Room Results - Partner X",
    warehouse_id="<sql_warehouse_id>",
    table_identifiers=["catalog.schema.overlap_results", "catalog.schema.match_rates"],
    description="Audience overlap analysis results with Partner X",
    instructions="""
    This space contains results from clean room audience overlap analysis.
    Key metrics: overlap_rate, match_count, reach, frequency.
    When asked about demographics, join on the age_group and gender columns.
    Always include privacy thresholds in context.
    """,
    sample_sql_queries=[
        "SELECT age_group, gender, overlap_rate FROM overlap_results ORDER BY overlap_rate DESC",
        "SELECT SUM(matched_users) as total_reach FROM match_rates WHERE segment = '{segment}'",
    ]
)
```

**Calling from the App (Conversation API):**

```python
# Start conversation
conv = w.genie.start_conversation(
    space_id=space.space_id,
    content="What's the overlap rate for women 25-34?"
)

# Poll for completion
import time
while True:
    msg = w.genie.get_message(space_id=space.space_id,
                              conversation_id=conv.conversation_id,
                              message_id=conv.message_id)
    if msg.status == "COMPLETED":
        break
    time.sleep(2)

# Get results
for attachment in msg.attachments:
    if attachment.query:
        result = w.genie.get_query_result(
            space_id=space.space_id,
            conversation_id=conv.conversation_id,
            message_id=conv.message_id,
            attachment_id=attachment.id
        )
        # result.columns, result.data (up to 5,000 rows)
```

### 8.3 Agent Framework Integration

**Multi-Agent Orchestrator (OpenAI Agents SDK):**

```python
# agent_server/agent.py
from openai import OpenAI
from agents import Agent, Runner, function_tool

client = OpenAI(
    base_url=f"https://{WORKSPACE_HOST}/serving-endpoints",
    api_key=DATABRICKS_TOKEN
)

@function_tool
def create_clean_room(name: str, cloud: str, collaborators: list[str]) -> str:
    """Create a new Databricks Clean Room for data collaboration."""
    from databricks.sdk import WorkspaceClient
    w = WorkspaceClient()
    cr = w.clean_rooms.create(
        name=name,
        cloud=cloud,
        collaborators=[CleanRoomCollaborator(global_metastore_id=c) for c in collaborators]
    )
    return f"Clean room '{name}' created. ID: {cr.name}"

@function_tool
def run_overlap_analysis(clean_room_name: str, notebook_name: str) -> str:
    """Execute an overlap analysis notebook in a clean room."""
    w = WorkspaceClient()
    run = w.clean_room_task_runs.create(
        clean_room_name=clean_room_name,
        notebook_name=notebook_name
    )
    return f"Run started. ID: {run.run_id}. Status: {run.status}"

@function_tool
def query_genie(space_id: str, question: str) -> str:
    """Ask a natural language question about clean room results."""
    w = WorkspaceClient()
    conv = w.genie.start_conversation(space_id=space_id, content=question)
    # ... poll and return results ...

clean_room_agent = Agent(
    name="Clean Room Manager",
    model="databricks-claude-sonnet-4-6",
    instructions="You manage Databricks Clean Rooms. Help users create rooms, add data, run analyses.",
    tools=[create_clean_room, run_overlap_analysis, query_genie]
)
```

---

## 9. Build Phases

### Phase 1: Core Platform + Basic Clean Room UI (Weeks 1-5)

**Goal:** Match Snowflake's Audience Overlap template experience with a Databricks App.

| Component | Details |
|---|---|
| **React Frontend** | Clean room creation wizard, partner management, data asset configuration |
| **FastAPI Backend** | REST API wrapping Databricks SDK (Clean Rooms + Delta Sharing APIs) |
| **Lakebase** | App state schema (clean_room_configs, collaborators, data_assets, audit_log) |
| **Pre-built Template** | "Audience Overlap" parameterized notebook -- user selects match keys + segments via UI, app generates and submits |
| **Results Dashboard** | Overlap statistics, match rate, basic Plotly visualizations |
| **Privacy Controls** | Configurable k-anonymity thresholds in UI |
| **Delta Sharing Mode** | Basic share creation/management as alternative to Clean Rooms |

**Demo story:** "A media planner creates a clean room with a publisher, runs an audience overlap analysis with zero code, and sees match rates in 10 minutes."

### Phase 2: AI Layer + Advanced AdTech (Weeks 6-10)

**Goal:** Differentiate from all competitors with AI-native experience.

| Component | Details |
|---|---|
| **Genie Integration** | Auto-create Genie spaces on CR output tables. NL query interface in app. |
| **NL Audience Builder** | Agent that translates "Find women 25-44 who shop organic" into segment definition + CR run |
| **Privacy Advisor Agent** | Recommends k-anonymity thresholds, validates outputs |
| **Knowledge Assistant** | RAG over clean room docs, partner guides, privacy regulations |
| **Lookalike Modeling** | Trigger MLflow model training from UI, serve predictions |
| **Reach/Frequency Dashboard** | Advanced analytics on overlap results |

**Demo story:** "A planner types 'Find high-value streaming audiences that overlap with our CRM in the 25-34 demo' and the app builds the audience, runs the analysis, and shows results -- all conversationally."

### Phase 3: Activation & Connections (Weeks 11-15)

**Goal:** Complete the loop from insight to action.

| Component | Details |
|---|---|
| **Hightouch Integration** | Connect via Partner Connect. Push segments to 250+ destinations from app UI. |
| **UID2/TTD Activation** | identity_map_v3 notebook integration. One-click UID2 resolution + TTD activation. |
| **Magnite Delta Sharing** | Automated share creation for Magnite activation. |
| **Meta CAPI** | Marketplace accelerator integration for conversion events. |
| **Identity Resolution Plugins** | Pluggable LiveRamp RampID, Epsilon, Acxiom connectors. |
| **Lakeflow Connect Ingestion** | Configure data source connections from app UI. |
| **Activation Agent** | AI agent that recommends and executes activation paths. |

**Demo story:** "After the overlap analysis, the planner asks the app to activate the segment to Magnite for CTV and The Trade Desk for programmatic. The app resolves identities via UID2 and pushes the audience -- all without leaving the app."

### Phase 4: Production Hardening & Marketplace (Weeks 16-20)

**Goal:** Deployable by any customer into their workspace.

| Component | Details |
|---|---|
| **Multi-tenant Clean Room Management** | Dashboard managing multiple clean rooms, partners, and analyses |
| **Scheduled Analyses** | Lakeflow Jobs integration for recurring overlap runs |
| **Reporting** | PDF/email reports, scheduled summaries |
| **RBAC** | Workspace-level permissions (admin, analyst, viewer) |
| **Monitoring** | Run status, cost tracking, privacy budget monitoring |
| **Error Handling** | Retry logic, graceful degradation, status monitoring |
| **Marketplace Listing** | Documentation, deployment guide, one-click install |
| **Healthcare Template** | HIPAA controls, clinical trial matching (first non-AdTech vertical) |

---

## 10. Open Questions & Risks

### Technical Risks

| Risk | Mitigation |
|---|---|
| **Genie Conversation API is Public Preview** | Build NL query as an optional enhancement, not core flow. Can fall back to pre-built SQL templates. |
| **Function Calling is Public Preview** | Agent tools work today but API may change. Abstract tool definitions behind an interface layer. |
| **Clean Rooms 10-collaborator limit** | Surface this limit clearly in UI. For multi-party use cases, explore hub-and-spoke pattern. |
| **Clean Rooms notebook approval cycle adds latency** | Use auto-approval rules for trusted partners. Pre-approve standard templates. |
| **Lakebase not GA on GCP** | Target AWS/Azure first. GCP expected later 2026. |
| **LiveRamp Embedded Identity is invite-only** | Use LiveRamp via Clean Rooms (GA) as fallback. Work with LiveRamp PM to get access. |

### Strategic Questions

| Question | Considerations |
|---|---|
| **Should the app embed Genie or build its own NL→SQL?** | Genie is curated and accurate but limited to 30 tables/5 qpm. Custom NL→SQL via Foundation Model API is more flexible but less accurate. **Recommendation:** Start with Genie, add custom as supplement. |
| **How to handle identity resolution pricing?** | LiveRamp, Epsilon, etc. charge per-resolution. The app should surface cost estimates before triggering resolution. |
| **Should the app call Clean Rooms API or generate notebooks for manual execution?** | Fully automated (API) is better UX but riskier. **Recommendation:** Phase 1 generates notebooks + manages approval via UI. Phase 2+ adds full API automation. |
| **Amelia Chu's existing app** | Must review her architecture before building. Could accelerate Phase 1 significantly or change the approach entirely. |
| **Product team alignment** | The "Codeless Clean Rooms" initiative and your app are complementary (templates vs. full UI). Brief Akram Chetibi's team early to avoid duplicated effort and potentially get product support. |

### Immediate Next Steps

1. **Contact Amelia Chu** -- review her Audience Activation Clean Room App code, architecture, lessons learned
2. **Read the Codeless Clean Rooms Confluence spec** to understand template format and align
3. **Brief Akram Chetibi** (PM) on your app plan -- get buy-in and avoid conflict
4. **Set up dev environment**: Databricks App + Lakebase + test Clean Room (self-collaboration mode)
5. **Build Phase 1 core** -- React + FastAPI + Lakebase schema + first CR template

---

## Sources

### Databricks Platform
- [Clean Rooms docs](https://docs.databricks.com/aws/en/clean-rooms/) | [Clean Rooms API](https://docs.databricks.com/api/workspace/cleanrooms) | [Python SDK](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/sharing/clean_rooms.html)
- [Databricks Apps docs](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/) | [React tutorial](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/tutorial-node)
- [Lakebase docs](https://docs.databricks.com/aws/en/oltp/) | [Apps + Lakebase tutorial](https://docs.databricks.com/aws/en/oltp/projects/tutorial-databricks-apps-autoscaling) | [Lakebase GA blog](https://www.databricks.com/blog/databricks-lakebase-generally-available)
- [Delta Sharing docs](https://docs.databricks.com/aws/en/delta-sharing/) | [Shares API](https://docs.databricks.com/api/workspace/shares)
- [Genie Conversation API](https://docs.databricks.com/aws/en/genie/conversation-api) | [Genie REST API](https://docs.databricks.com/api/workspace/genie) | [Genie GA blog](https://www.databricks.com/blog/aibi-genie-now-generally-available)
- [Agent Framework docs](https://docs.databricks.com/aws/en/generative-ai/agent-framework/agent-tool) | [Multi-agent on Apps](https://docs.databricks.com/aws/en/generative-ai/agent-framework/multi-agent-apps)
- [Foundation Model API](https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/supported-models) | [Function calling](https://docs.databricks.com/aws/en/machine-learning/model-serving/function-calling)
- [Vector Search](https://docs.databricks.com/aws/en/vector-search/vector-search) | [MLflow 3](https://docs.databricks.com/aws/en/mlflow/)
- [Lakeflow Connect connectors](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/)

### Partner & Identity
- [UID2 Databricks Integration](https://unifiedid.com/docs/guides/integration-databricks) | [TTD + Databricks blog](https://www.databricks.com/blog/accelerating-secure-interoperable-identity-collaboration-trade-desk-and-databricks-partnership)
- [LiveRamp Embedded Identity in Databricks](https://docs.liveramp.com/identity/en/liveramp-embedded-identity-in-databricks.html) | [LiveRamp platform](https://liveramp.com/our-platform/clean-rooms)
- [Epsilon on Marketplace](https://marketplace.databricks.com/details/3fcd1d2d-cbec-489b-895a-0be071383efa/Epsilon_Epsilon-CDP) | [Acxiom on Marketplace](https://marketplace.databricks.com/details/4b2a4612-9536-4087-ad29-1e49aa2074d2/Acxiom-LLC_Real-ID-Identity-Resolution)
- [Hightouch Databricks integration](https://docs.databricks.com/aws/en/partners/reverse-etl/hightouch) | [Hightouch AIR blog](https://www.databricks.com/blog/adaptive-identity-resolution-databricks-hightouch)
- [Magnite + Databricks](https://www.databricks.com/blog/magnite-and-databricks-announce-new-partnership-transform-ad-data-activation) | [Adstra + Clean Rooms](https://www.databricks.com/blog/marketing-cloud-and-adstra-deliver-identity-resolution-through-databricks-clean-rooms-secure)
- [Meta CAPI on Databricks](https://www.databricks.com/blog/activate-first-party-data-meta-conversions-api-databricks)

### Walled Gardens & Activation
- [Google Data Manager API](https://developers.google.com/data-manager/api/devguides/audiences/google-ads/customer-match) | [Google Ads API changes](https://ads-developers.googleblog.com/2026/03/changes-to-customer-match-support-in.html)
- [Hightouch ID Express (TTD UID2)](https://hightouch.com/blog/id-express-the-trade-desk-uid2)

### Internal (Databricks Employees Only)
- [Codeless Clean Rooms spec](https://databricks.atlassian.net/wiki/spaces/UN/pages/5140808279)
- [Clean Room Template in Marketplace](https://databricks.atlassian.net/wiki/spaces/UN/pages/5143167840)
- [Field Guide (go/cleanrooms/fieldguide)](https://docs.google.com/document/d/15B3yrNubBqLjXJXKJy5X64GK6-MCEG4JQBnJTrb3bdY)
- [App UI for Business Users deck](https://docs.google.com/presentation/d/1WB5MwFhaPLO5m1Z3P627oYyTV11EfBpB6AeMR6h6t50)
- [Q1 FY27 Roadmap (go/baseline)](https://docs.google.com/document/d/1vL-8fu65LHY6P_VSj3kiYZMNW6OI_MLT0mzt8Okvuwg)
