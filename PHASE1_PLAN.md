# Phase 1: Clean Room Companion App -- Build Plan

**Date:** 2026-04-13
**Goal:** Build a Databricks App that complements the native Clean Rooms UI with business-user workflows, audience-centric views, and AI-native foundations
**Key Constraint:** Complement, not replace. The native UI handles CRUD; this app handles workflows.
**Timeline:** 4-5 weeks to demo-ready MVP

---

## Design Philosophy

### Complement, Not Replace

The native Databricks Clean Rooms UI (Catalog > Clean Rooms) handles:
- Clean room creation, configuration, and deletion
- Adding/removing data assets and notebooks
- Notebook review and approval workflows
- Run execution and monitoring
- Output table management

**This app adds what the native UI cannot do:**

| Native UI Does | This App Adds |
|---|---|
| Create a clean room | Guided wizard with partner templates and pre-configured notebooks |
| Add tables manually | Smart data asset picker with schema preview and compatibility checks |
| Write/approve notebooks | Pre-built analysis templates (audience overlap, match rate, reach/freq) that users configure via forms -- no code |
| View raw output tables | Visual dashboards: overlap Venn diagrams, reach/frequency charts, match rate trends |
| Manual workflow | Status tracking dashboard across all clean rooms, partners, and analyses |
| No AI | AI chat panel (Genie) for NL questions about results (Phase 1 foundation, full integration Phase 2) |
| No activation | Audience export wizard with destination picker (Phase 1 foundation, full integration Phase 3) |

### AI-Native Foundations (Phase 1 Hooks)

Phase 1 builds the **structural hooks** for AI features, with full AI integration in Phase 2:

| Phase 1 (Build Now) | Phase 2 (Wire Up Later) |
|---|---|
| Chat panel UI component (GenieChat from AppKit) | Connect to Genie Conversation API on CR output tables |
| "Describe your audience" text input in segment builder | NL Audience Builder Agent translates to CR parameters |
| "Recommended thresholds" placeholder in privacy settings | Privacy Advisor Agent analyzes data and recommends |
| "Explain these results" button on dashboards | Foundation Model API generates NL summaries |
| Suggested next actions panel | Orchestrator Agent recommends workflows |

---

## Technology Stack

### Framework: AppKit (Official Databricks SDK)

```
@databricks/appkit         -- Backend SDK (Node.js + Express)
@databricks/appkit-ui      -- React component library (55+ shadcn/ui components)
```

**Why AppKit over custom React+FastAPI:**
- Official Databricks SDK -- maintained, documented, supported
- Pre-built **GenieChat** component for AI chat panel
- Pre-built **DataTable**, chart components (ECharts), file browser
- Complete Databricks theme (OKLCH colors, light/dark mode, chart palettes)
- Has `CLAUDE.md` -- optimized for Claude Code development
- Templates via `databricks apps init` -- instant scaffolding
- Same shadcn/ui + Tailwind + Radix foundation as the workspace UI

**Starting template:** `appkit-all-in-one` (includes analytics dashboards, Genie chat, Lakebase CRUD, file browser)

### Full Stack

| Layer | Technology | Notes |
|---|---|---|
| **Frontend** | React + TypeScript + Vite | AppKit scaffolding |
| **UI Components** | `@databricks/appkit-ui` | shadcn/ui + Radix + Tailwind + ECharts |
| **Backend** | Node.js + Express (AppKit) | AppKit plugins for SQL, Lakebase, Genie |
| **App State** | Lakebase (PostgreSQL 17) | Sub-10ms, auto-provisioned service principal |
| **Bulk Data** | Delta Lake + Unity Catalog | CR outputs, segments, ML features |
| **AI Chat** | GenieChat component → Genie Conversation API | Built-in AppKit component |
| **Deployment** | Databricks Asset Bundles (`databricks.yml`) | `databricks apps deploy` |

### Databricks Theming

AppKit handles this automatically. Key details for customization:

```css
/* AppKit theme (globals.css) -- already included */
/* Light mode: white bg, dark slate primary, neutral grays */
/* Dark mode: near-black bg, light gray primary */
/* Brand accent: #FF3621 (Databricks orange) -- use sparingly for logos/CTAs */
/* Chart palette: Blue, Teal, Purple, Amber, Rose, Cyan, Lavender, Emerald */
```

**How to give Claude Code the right context:**
1. The AppKit repo has a `CLAUDE.md` -- clone the repo and let Claude Code read it
2. Import components from `@databricks/appkit-ui/react`
3. Import styles via `@import "@databricks/appkit-ui/styles.css"`
4. Use the built-in chart components (AreaChart, BarChart, PieChart, etc.)
5. Use the Sidebar component for navigation
6. Dark mode works out of the box via `.dark` class

**Key repos to reference:**
- [databricks/appkit](https://github.com/databricks/appkit) -- SDK + component library
- [databricks/app-templates](https://github.com/databricks/app-templates) -- official templates
- [databricks-solutions/claude-databricks-app-template](https://github.com/databricks-solutions/claude-databricks-app-template) -- Claude Code workflow
- [AppKit docs](https://databricks.github.io/appkit/)

---

## App Structure

### Information Architecture

```
┌─────────────────────────────────────────────────┐
│  Clean Room Companion                    [⚙] [👤]│
├────────────┬────────────────────────────────────┤
│            │                                     │
│  SIDEBAR   │  MAIN CONTENT                      │
│            │                                     │
│  Dashboard │  [Selected Page Content]            │
│  ─────────│                                     │
│  Clean     │                                     │
│  Rooms     │                                     │
│  ─────────│                                     │
│  Partners  │                                     │
│  ─────────│                                     │
│  Templates │                                     │
│  ─────────│                                     │
│  Audiences │                                     │
│  ─────────│                                     │
│            │                                     │
│  ─────────│                                     │
│  AI Chat   │                                     │
│  (collaps) │                                     │
│            │                                     │
└────────────┴────────────────────────────────────┘
```

### Pages & Routes

#### 1. Dashboard (`/`)
**Purpose:** At-a-glance status across all clean rooms, recent activity, and quick actions.

```
┌──────────────────────────────────────────────────────────┐
│  Dashboard                                                │
│                                                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    │
│  │ Active   │ │ Pending  │ │ Completed│ │ Partners │    │
│  │ Rooms: 4 │ │ Approvals│ │ Analyses │ │ Total: 7 │    │
│  │          │ │    : 2   │ │   : 12   │ │          │    │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘    │
│                                                           │
│  Recent Activity                                          │
│  ┌───────────────────────────────────────────────────┐   │
│  │ ● Partner X approved notebook "overlap_v3"   2h ago│  │
│  │ ● Overlap analysis completed - 34.2% match   4h ago│  │
│  │ ● New clean room created with Partner Y      1d ago│  │
│  │ ● Audience "High-Value Streamers" exported   2d ago│  │
│  └───────────────────────────────────────────────────┘   │
│                                                           │
│  Quick Actions                                            │
│  [+ New Analysis]  [+ Add Partner]  [View All Rooms]     │
│                                                           │
│  AI Insights (Phase 2 placeholder)                        │
│  ┌───────────────────────────────────────────────────┐   │
│  │ 💡 "Partner X's overlap rate increased 12% since  │   │
│  │    last month. Consider expanding the segment."   │   │
│  └───────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

**Data sources:**
- Lakebase: `clean_room_configs`, `analysis_runs`, `audit_log`
- Databricks API: `w.clean_rooms.list()` for live status sync

---

#### 2. Clean Rooms (`/clean-rooms`)
**Purpose:** List and manage all clean rooms. Links to native UI for advanced config.

```
┌──────────────────────────────────────────────────────────┐
│  Clean Rooms                          [+ New Clean Room] │
│                                                           │
│  ┌─ Filter: [All ▼] [Active ▼] [Search...] ──────────┐ │
│                                                           │
│  ┌───────────────────────────────────────────────────┐   │
│  │ Name            │ Partners │ Status  │ Last Run   │   │
│  │─────────────────┼──────────┼─────────┼────────────│   │
│  │ IAS Audience     │ IAS      │ Active  │ 2h ago     │   │
│  │ Magnite CTV      │ Magnite  │ Active  │ 1d ago     │   │
│  │ Affinity Overlap  │ Affinity │ Pending │ Never      │   │
│  │ Weather Co Test   │ Weather  │ Draft   │ Never      │   │
│  └───────────────────────────────────────────────────┘   │
│                                                           │
│  Clicking a row → Clean Room Detail page                  │
└──────────────────────────────────────────────────────────┘
```

**Clean Room Detail (`/clean-rooms/:id`):**
- Overview tab: metadata, collaborators, status, link to native UI
- Data Assets tab: tables shared, schema preview
- Analyses tab: list of runs, status, results (links to Results Dashboard)
- Activity tab: timeline of events (created, assets added, notebooks approved, runs completed)

---

#### 3. New Analysis Wizard (`/clean-rooms/:id/new-analysis`)
**Purpose:** The core value-add. Guided, no-code workflow to run an analysis in a clean room.

```
Step 1: Choose Analysis Type
┌──────────────────────────────────────────────────────────┐
│  What would you like to analyze?                          │
│                                                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  Audience    │  │  Match Rate │  │  Custom      │     │
│  │  Overlap     │  │  Analysis   │  │  Query       │     │
│  │             │  │             │  │             │     │
│  │  Find common │  │  Measure ID │  │  Write SQL   │     │
│  │  audiences   │  │  match rate │  │  or upload   │     │
│  │  across      │  │  between    │  │  notebook    │     │
│  │  datasets    │  │  datasets   │  │              │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                           │
│  🔮 Describe in natural language (Phase 2)               │
│  ┌───────────────────────────────────────────────────┐   │
│  │ "Find women 25-44 who overlap with Magnite's..."  │   │
│  └───────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘

Step 2: Configure Parameters
┌──────────────────────────────────────────────────────────┐
│  Audience Overlap Configuration                           │
│                                                           │
│  Your Dataset                                             │
│  Table: [catalog.schema.customers        ▼]              │
│  Match Column: [email_hash               ▼]              │
│                                                           │
│  Partner Dataset                                          │
│  Table: [partner_catalog.schema.audience ▼]              │
│  Match Column: [hashed_email             ▼]              │
│                                                           │
│  Segmentation (optional)                                  │
│  Segment By: [+ Add attribute]                           │
│    ┌──────────────────────────────┐                      │
│    │ age_group   [✓]              │                      │
│    │ gender      [✓]              │                      │
│    │ region      [ ]              │                      │
│    └──────────────────────────────┘                      │
│                                                           │
│  Privacy Settings                                         │
│  K-Anonymity Threshold: [50      ]                       │
│  ℹ️ Minimum group size for results. Recommended: 50+     │
│  🔮 "Suggest threshold" (Phase 2 - Privacy Advisor)      │
│                                                           │
│  [Back]                              [Review & Submit →] │
└──────────────────────────────────────────────────────────┘

Step 3: Review & Submit
┌──────────────────────────────────────────────────────────┐
│  Review Analysis Configuration                            │
│                                                           │
│  Analysis Type: Audience Overlap                          │
│  Clean Room: IAS Audience                                 │
│  Your Table: catalog.schema.customers (email_hash)       │
│  Partner Table: partner.schema.audience (hashed_email)   │
│  Segments: age_group, gender                             │
│  K-Anonymity: 50                                          │
│                                                           │
│  📋 Generated Notebook Preview                           │
│  ┌───────────────────────────────────────────────────┐   │
│  │ # Audience Overlap Analysis                        │   │
│  │ # Auto-generated by Clean Room Companion           │   │
│  │                                                     │   │
│  │ df_yours = spark.table("catalog.schema.customers") │   │
│  │ df_partner = spark.table("partner.schema.audience")│   │
│  │ ...                                                 │   │
│  └───────────────────────────────────────────────────┘   │
│                                                           │
│  ⚠️ This notebook will be submitted to the clean room    │
│     and requires partner approval before execution.       │
│                                                           │
│  [Back]                    [Submit for Approval →]        │
└──────────────────────────────────────────────────────────┘
```

**What happens on submit:**
1. App generates a parameterized notebook from the template
2. Calls `w.clean_room_assets.create()` to add notebook to the clean room
3. Creates `analysis_runs` record in Lakebase with status `pending_approval`
4. Shows the user the approval status and notifies when partner approves
5. Once approved, user can click "Run" → calls `w.clean_room_task_runs.create()`

---

#### 4. Results Dashboard (`/clean-rooms/:id/results/:run_id`)
**Purpose:** Visual, business-friendly view of clean room analysis results.

```
┌──────────────────────────────────────────────────────────┐
│  Results: Audience Overlap with IAS    Run: 2026-04-13   │
│  Status: ✅ Completed                                     │
│                                                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ Overlap  │ │ Your     │ │ Partner  │ │ Unique   │   │
│  │ Rate     │ │ Audience │ │ Audience │ │ to You   │   │
│  │  34.2%   │ │  1.2M    │ │  890K    │ │   792K   │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
│                                                           │
│  ┌─────────────────────┐ ┌─────────────────────────────┐ │
│  │   Overlap by        │ │   Overlap by Gender         │ │
│  │   Age Group         │ │                             │ │
│  │                     │ │   ██████████ F: 38.1%       │ │
│  │   18-24: ███ 22%    │ │   ████████   M: 31.4%      │ │
│  │   25-34: ██████ 41% │ │   ███        Other: 18.7%  │ │
│  │   35-44: █████ 36%  │ │                             │ │
│  │   45-54: ███ 28%    │ │                             │ │
│  │   55+:   ██ 19%     │ │                             │ │
│  └─────────────────────┘ └─────────────────────────────┘ │
│                                                           │
│  🔮 "Explain these results" (Phase 2 - AI summary)       │
│                                                           │
│  Actions:                                                 │
│  [📤 Export Results]  [🔄 Re-run Analysis]               │
│  [📊 Create Audience from Overlap] (Phase 3)             │
│  [🚀 Activate to Destination] (Phase 3)                  │
└──────────────────────────────────────────────────────────┘
```

**Charts:** AppKit's ECharts components (BarChart, PieChart, AreaChart) with the Databricks categorical color palette.

---

#### 5. Partners (`/partners`)
**Purpose:** Manage partner relationships across clean rooms. Track who you collaborate with.

```
┌──────────────────────────────────────────────────────────┐
│  Partners                                  [+ Add Partner]│
│                                                           │
│  ┌───────────────────────────────────────────────────┐   │
│  │ Partner        │ Clean Rooms │ Analyses │ Status   │   │
│  │────────────────┼─────────────┼──────────┼──────────│   │
│  │ IAS            │ 2           │ 8        │ Active   │   │
│  │ Magnite        │ 1           │ 3        │ Active   │   │
│  │ Affinity Sol.  │ 1           │ 0        │ Pending  │   │
│  │ Weather Co.    │ 1           │ 5        │ Active   │   │
│  └───────────────────────────────────────────────────┘   │
│                                                           │
│  Partner Detail → sharing identifier, clean rooms list,   │
│  analysis history, approval response times                │
└──────────────────────────────────────────────────────────┘
```

---

#### 6. Templates (`/templates`)
**Purpose:** Library of pre-built analysis templates. Users configure parameters, not code.

```
┌──────────────────────────────────────────────────────────┐
│  Analysis Templates                                       │
│                                                           │
│  ┌─────────────────────────────┐  ┌─────────────────────┐│
│  │  📊 Audience Overlap        │  │  🔗 Match Rate      ││
│  │                             │  │                     ││
│  │  Find common audiences     │  │  Measure identity   ││
│  │  between your data and a   │  │  match rate across  ││
│  │  partner's data.           │  │  two datasets.      ││
│  │                             │  │                     ││
│  │  Parameters:               │  │  Parameters:        ││
│  │  • Match columns           │  │  • ID columns       ││
│  │  • Segment attributes      │  │  • ID types         ││
│  │  • K-anonymity threshold   │  │  • K-anonymity      ││
│  │                             │  │                     ││
│  │  [Use Template]            │  │  [Use Template]     ││
│  └─────────────────────────────┘  └─────────────────────┘│
│                                                           │
│  ┌─────────────────────────────┐  ┌─────────────────────┐│
│  │  📈 Reach & Frequency       │  │  📝 Custom SQL      ││
│  │                             │  │                     ││
│  │  Measure audience reach    │  │  Write your own SQL ││
│  │  and impression frequency  │  │  query against clean ││
│  │  across partner inventory. │  │  room data.         ││
│  │                             │  │                     ││
│  │  [Use Template]            │  │  [Use Template]     ││
│  └─────────────────────────────┘  └─────────────────────┘│
│                                                           │
│  🔮 Phase 2: AI-generated templates from NL descriptions │
└──────────────────────────────────────────────────────────┘
```

**Phase 1 templates (notebooks):**
1. **Audience Overlap** -- join on match columns, compute overlap %, segment by attributes, enforce k-anonymity
2. **Match Rate** -- count matched IDs by type (HEM, MAID, UID2), compute match rate %
3. **Custom SQL** -- raw SQL editor for advanced users (links to notebook in native UI)

**Phase 2 additions:** Reach & Frequency, Lookalike Seed, Attribution, Identity Resolution

---

#### 7. AI Chat Panel (Collapsible Sidebar)
**Purpose:** Always-available AI assistant. Phase 1 is the UI shell; Phase 2 connects to Genie.

```
┌──────────────────────┐
│  AI Assistant    [▼]  │
│                       │
│  ┌─────────────────┐ │
│  │ How can I help? │ │
│  └─────────────────┘ │
│                       │
│  Ask about your clean │
│  room results, get    │
│  recommendations, or  │
│  explore your data.   │
│                       │
│  Example questions:   │
│  • "What's the overlap│
│    rate with IAS?"    │
│  • "Which segments    │
│    have the highest   │
│    match rate?"       │
│  • "Suggest privacy   │
│    thresholds"        │
│                       │
│  ┌─────────────────┐ │
│  │ Type a message..│ │
│  │            [Send]│ │
│  └─────────────────┘ │
│                       │
│  ⚠️ AI features       │
│  coming in Phase 2    │
└──────────────────────┘
```

**Phase 1:** GenieChat component from AppKit, rendered but with a "coming soon" state that shows example questions and links to relevant views. The chat UI skeleton is fully functional so that Phase 2 simply wires it to the Genie Conversation API.

---

## Lakebase Schema (Phase 1 Subset)

```sql
-- Core entities
CREATE TABLE clean_room_configs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    databricks_cr_name TEXT UNIQUE,       -- maps to actual Databricks Clean Room
    description TEXT,
    status TEXT NOT NULL DEFAULT 'draft',  -- draft | active | completed | archived
    cloud TEXT,                            -- aws | azure | gcp
    region TEXT,
    created_by TEXT NOT NULL,
    config JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE partners (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    organization TEXT,
    sharing_identifier TEXT,              -- Databricks global_metastore_id:workspace_id:email
    contact_email TEXT,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE clean_room_partners (
    clean_room_config_id UUID REFERENCES clean_room_configs(id),
    partner_id UUID REFERENCES partners(id),
    role TEXT NOT NULL DEFAULT 'collaborator',  -- creator | collaborator
    approval_status TEXT DEFAULT 'pending',     -- pending | approved | rejected
    invited_at TIMESTAMPTZ DEFAULT now(),
    responded_at TIMESTAMPTZ,
    PRIMARY KEY (clean_room_config_id, partner_id)
);

CREATE TABLE analysis_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,                     -- 'audience_overlap' | 'match_rate' | 'custom_sql'
    display_name TEXT NOT NULL,
    description TEXT,
    notebook_template TEXT NOT NULL,         -- parameterized notebook content
    parameter_schema JSONB NOT NULL,        -- JSON Schema for the configuration form
    category TEXT DEFAULT 'general',        -- 'general' | 'adtech' | 'healthcare' | 'fsi'
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE analysis_runs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    clean_room_config_id UUID REFERENCES clean_room_configs(id),
    template_id UUID REFERENCES analysis_templates(id),
    name TEXT NOT NULL,
    parameters JSONB NOT NULL,              -- user-configured parameters
    generated_notebook TEXT,                -- rendered notebook content
    databricks_run_id TEXT,                 -- maps to Clean Room task run
    status TEXT NOT NULL DEFAULT 'configuring',
        -- configuring | pending_approval | approved | running | completed | failed
    output_table TEXT,                      -- UC path to results
    privacy_config JSONB DEFAULT '{}',      -- k-anonymity threshold, etc.
    metrics JSONB,                          -- overlap_rate, match_count, etc. (populated on completion)
    submitted_at TIMESTAMPTZ,
    approved_at TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    created_by TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE activity_log (
    id BIGSERIAL PRIMARY KEY,
    user_id TEXT NOT NULL,
    action TEXT NOT NULL,                    -- 'created_room' | 'added_partner' | 'submitted_analysis' | etc.
    entity_type TEXT NOT NULL,               -- 'clean_room' | 'partner' | 'analysis' | 'template'
    entity_id UUID,
    details JSONB,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Indexes
CREATE INDEX idx_analysis_runs_status ON analysis_runs(status);
CREATE INDEX idx_analysis_runs_cr ON analysis_runs(clean_room_config_id);
CREATE INDEX idx_activity_log_entity ON activity_log(entity_type, entity_id);
CREATE INDEX idx_activity_log_created ON activity_log(created_at DESC);
```

---

## Backend API Routes (Phase 1)

```
# Clean Rooms
GET    /api/clean-rooms                    -- List all (joins Lakebase + Databricks API)
GET    /api/clean-rooms/:id                -- Detail (Lakebase config + live Databricks status)
POST   /api/clean-rooms                    -- Create (writes to Lakebase + calls Databricks API)
PATCH  /api/clean-rooms/:id                -- Update config
DELETE /api/clean-rooms/:id                -- Archive (soft delete in Lakebase)

# Partners
GET    /api/partners                       -- List all
POST   /api/partners                       -- Add new
GET    /api/partners/:id                   -- Detail + clean room history
PATCH  /api/partners/:id                   -- Update

# Analysis
GET    /api/templates                      -- List analysis templates
POST   /api/clean-rooms/:id/analyses       -- Create new analysis (configure + generate notebook)
GET    /api/clean-rooms/:id/analyses       -- List analyses for a clean room
GET    /api/analyses/:id                   -- Analysis detail + status
POST   /api/analyses/:id/submit            -- Submit notebook to clean room for approval
POST   /api/analyses/:id/run               -- Execute approved notebook
GET    /api/analyses/:id/results           -- Fetch output table data for visualization

# Dashboard
GET    /api/dashboard/stats                -- Aggregate metrics for dashboard cards
GET    /api/dashboard/activity             -- Recent activity feed

# Sync
POST   /api/sync/clean-rooms              -- Sync Databricks Clean Room state → Lakebase
```

---

## Notebook Templates (Phase 1)

### Template 1: Audience Overlap

```python
# Template parameters: {{your_table}}, {{partner_table}}, {{match_column_yours}},
#   {{match_column_partner}}, {{segment_columns}}, {{k_anonymity_threshold}}

from pyspark.sql import functions as F

# Load datasets
df_yours = spark.table("{{your_table}}")
df_partner = spark.table("{{partner_table}}")

# Compute overlap
df_overlap = df_yours.join(
    df_partner,
    df_yours["{{match_column_yours}}"] == df_partner["{{match_column_partner}}"],
    "inner"
)

# Aggregate metrics
your_count = df_yours.count()
partner_count = df_partner.count()
overlap_count = df_overlap.count()
overlap_rate = overlap_count / your_count if your_count > 0 else 0

# Summary metrics
summary = spark.createDataFrame([{
    "your_audience_size": your_count,
    "partner_audience_size": partner_count,
    "overlap_count": overlap_count,
    "overlap_rate": round(overlap_rate, 4),
    "unique_to_you": your_count - overlap_count,
    "unique_to_partner": partner_count - overlap_count
}])
summary.write.mode("overwrite").saveAsTable("{{output_table}}_summary")

# Segment breakdown (with k-anonymity)
{% for col in segment_columns %}
segment_{{col}} = df_overlap.groupBy("{{col}}").agg(
    F.count("*").alias("overlap_count"),
    F.lit(your_count).alias("total_yours")
).filter(F.col("overlap_count") >= {{k_anonymity_threshold}})
segment_{{col}} = segment_{{col}}.withColumn(
    "overlap_rate", F.round(F.col("overlap_count") / F.col("total_yours"), 4)
)
segment_{{col}}.write.mode("overwrite").saveAsTable("{{output_table}}_by_{{col}}")
{% endfor %}
```

### Template 2: Match Rate

```python
# Template parameters: {{your_table}}, {{partner_table}},
#   {{id_columns}} (list of {yours, partner, type}), {{k_anonymity_threshold}}

from pyspark.sql import functions as F

df_yours = spark.table("{{your_table}}")
df_partner = spark.table("{{partner_table}}")

results = []
{% for id_col in id_columns %}
match_count = df_yours.join(
    df_partner,
    df_yours["{{id_col.yours}}"] == df_partner["{{id_col.partner}}"],
    "inner"
).count()
your_count = df_yours.filter(F.col("{{id_col.yours}}").isNotNull()).count()
results.append({
    "id_type": "{{id_col.type}}",
    "your_count": your_count,
    "match_count": match_count,
    "match_rate": round(match_count / your_count, 4) if your_count > 0 else 0
})
{% endfor %}

match_rates = spark.createDataFrame(results)
match_rates.filter(F.col("match_count") >= {{k_anonymity_threshold}}) \
    .write.mode("overwrite").saveAsTable("{{output_table}}_match_rates")
```

---

## Project File Structure

```
clean-rooms-app/
├── client/                          # React frontend
│   ├── src/
│   │   ├── App.tsx                  # Router + Layout shell
│   │   ├── index.css                # @import appkit-ui styles
│   │   ├── pages/
│   │   │   ├── dashboard/
│   │   │   │   └── DashboardPage.tsx
│   │   │   ├── clean-rooms/
│   │   │   │   ├── CleanRoomsListPage.tsx
│   │   │   │   ├── CleanRoomDetailPage.tsx
│   │   │   │   └── NewAnalysisWizard.tsx    # The core wizard
│   │   │   ├── partners/
│   │   │   │   ├── PartnersListPage.tsx
│   │   │   │   └── PartnerDetailPage.tsx
│   │   │   ├── templates/
│   │   │   │   └── TemplatesPage.tsx
│   │   │   └── results/
│   │   │       └── ResultsDashboard.tsx     # Charts + metrics
│   │   ├── components/
│   │   │   ├── layout/
│   │   │   │   ├── AppSidebar.tsx
│   │   │   │   └── AppHeader.tsx
│   │   │   ├── clean-rooms/
│   │   │   │   ├── CleanRoomCard.tsx
│   │   │   │   ├── StatusBadge.tsx
│   │   │   │   └── ApprovalTracker.tsx
│   │   │   ├── analysis/
│   │   │   │   ├── TemplateSelector.tsx
│   │   │   │   ├── ParameterForm.tsx
│   │   │   │   ├── NotebookPreview.tsx
│   │   │   │   └── OverlapChart.tsx
│   │   │   ├── partners/
│   │   │   │   └── PartnerSelector.tsx
│   │   │   └── ai/
│   │   │       └── AIChatPanel.tsx          # GenieChat wrapper (Phase 2 ready)
│   │   └── lib/
│   │       ├── api.ts                       # API client
│   │       └── types.ts                     # TypeScript types
│   ├── components.json                      # shadcn/ui config
│   ├── tailwind.config.ts
│   └── vite.config.ts
├── server/                          # Node.js backend (AppKit)
│   ├── index.ts                     # Express app + AppKit plugins
│   ├── routes/
│   │   ├── cleanRooms.ts
│   │   ├── partners.ts
│   │   ├── analyses.ts
│   │   ├── templates.ts
│   │   └── dashboard.ts
│   ├── services/
│   │   ├── databricksClient.ts      # Databricks SDK wrapper
│   │   ├── cleanRoomService.ts      # Business logic
│   │   ├── notebookGenerator.ts     # Template → notebook rendering
│   │   └── syncService.ts           # Databricks ↔ Lakebase sync
│   └── db/
│       ├── schema.sql               # Lakebase schema
│       └── seeds.sql                # Default templates
├── notebooks/                       # Parameterized notebook templates
│   ├── audience_overlap.py.tmpl
│   ├── match_rate.py.tmpl
│   └── reach_frequency.py.tmpl
├── databricks.yml                   # Deployment config
├── app.yaml                         # App runtime config
└── appkit.plugins.json              # AppKit plugin declarations
```

---

## Week-by-Week Build Plan

### Week 1: Scaffold + Core Data Layer
- [ ] `databricks apps init` with `appkit-all-in-one` template
- [ ] Set up Lakebase instance, run schema.sql
- [ ] Build API routes for clean rooms CRUD (Lakebase + Databricks SDK)
- [ ] Build API routes for partners CRUD
- [ ] Sync service: pull existing Clean Room state from Databricks API into Lakebase
- [ ] Basic sidebar navigation, Dashboard page with placeholder cards

### Week 2: Analysis Wizard + Templates
- [ ] Build analysis_templates table and seed with Audience Overlap + Match Rate templates
- [ ] Build notebook generator service (template → rendered notebook with user parameters)
- [ ] Build the New Analysis Wizard (3-step form: type → configure → review)
- [ ] Wire wizard to Databricks API: submit notebook → track approval → run
- [ ] Build analysis status tracking (polling Databricks API for run status)

### Week 3: Results Dashboard + Charts
- [ ] Build Results Dashboard page with AppKit chart components
- [ ] Metric cards: overlap rate, audience sizes, match counts
- [ ] Bar charts for segment breakdowns (by age, gender, region)
- [ ] Pie/donut chart for overlap composition
- [ ] Wire results to actual Clean Room output tables (read from UC via SQL)
- [ ] Build Clean Room detail page with tabs (Overview, Assets, Analyses, Activity)

### Week 4: Polish + AI Foundations
- [ ] Dashboard page: aggregate stats, activity feed, quick actions
- [ ] Partners list and detail pages
- [ ] Templates library page
- [ ] AI Chat Panel: GenieChat component shell with "coming soon" state + example questions
- [ ] "Explain results" and "Suggest threshold" button placeholders
- [ ] Error handling, loading states, empty states
- [ ] Light/dark mode toggle
- [ ] Activity log tracking for all user actions

### Week 5: Testing + Demo Prep
- [ ] Self-collaboration clean room for testing (single metastore)
- [ ] End-to-end flow: create room → configure overlap → submit → approve → run → view results
- [ ] Synthetic test data for demo
- [ ] Deploy to Databricks workspace
- [ ] Demo script and walkthrough
- [ ] Identify customer pilot candidates (Amelia Chu's contacts, IAS, Affinity Solutions)

---

## Success Criteria (Phase 1)

| Criteria | Metric |
|---|---|
| **Time to first analysis** | < 10 minutes (vs. hours with notebooks today) |
| **Code required** | Zero -- all template-based |
| **Charts/visualizations** | 4+ chart types on results dashboard |
| **Templates available** | 2 (Audience Overlap, Match Rate) + Custom SQL |
| **AI foundations** | Chat panel UI shell, 3+ placeholder hooks for Phase 2 |
| **Databricks-native look** | Uses AppKit components, passes "looks like Databricks" test |
| **Deployment** | One-command deploy via `databricks apps deploy` |

---

## Immediate Next Steps

1. **Clone AppKit:** `git clone https://github.com/databricks/appkit` -- read the CLAUDE.md
2. **Scaffold:** `databricks apps init` → select `appkit-all-in-one`
3. **Provision Lakebase:** Create instance in workspace, run schema.sql
4. **Create test Clean Room:** Use self-collaboration mode for development
5. **Contact Amelia Chu:** Review her existing Audience Activation Clean Room App before building
