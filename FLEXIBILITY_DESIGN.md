# Flexibility & Customization Architecture

**Core Problem:** Every customer's data is different -- schemas, column names, identity types, table structures, and governance models are all unique. The app must work for any customer without per-customer code changes.

**Solution:** A three-layer architecture: **Schema Mapping** (connect to any data), **Template Engine** (flexible analysis), and **AI Adaptation** (handles the long tail).

---

## 1. AI/BI Dashboards in the Analyze Stage

### Where They Fit

There are **three visualization tiers** in the app, each serving a different need:

| Tier | Technology | When to Use | User Experience |
|---|---|---|---|
| **Tier 1: In-App Charts** | AppKit ECharts components | Quick metrics, always-visible KPIs, overlap visualizations | Instant, embedded in app pages, fully interactive |
| **Tier 2: AI/BI Dashboards** | Embedded Lakeview dashboards | Deep-dive analysis, ad-hoc exploration, shareable reports | Rich, filterable, Genie-powered Q&A built in |
| **Tier 3: Genie Conversational** | Genie Conversation API | Free-form questions, AI-generated charts, exploratory analysis | Conversational, dynamic, unpredictable |

### How They Work Together in the Results Flow

```
┌─ Results Page ──────────────────────────────────────────────┐
│                                                              │
│  TIER 1: In-App Summary (AppKit ECharts)                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ Overlap  │ │ Your     │ │ Partner  │ │ Match    │      │
│  │  34.2%   │ │  156.3K  │ │  890.1K  │ │  Rate    │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
│  [Simple bar chart for segment breakdown]                    │
│                                                              │
│  Always visible. Loads instantly from pre-computed metrics   │
│  stored in Lakebase (synced from CR output tables).         │
│                                                              │
│  ────────────────────────────────────────────────────────── │
│                                                              │
│  TIER 2: Deep Dive Dashboard                                │
│  [📊 Open Full Dashboard]                                   │
│  → Opens embedded AI/BI Lakeview dashboard                  │
│  → Dashboard auto-created per analysis run                  │
│  → Pointed at the CR output tables                          │
│  → User can filter, drill down, cross-tab                   │
│  → "Ask Genie" button for NL questions                      │
│  → Can be shared with stakeholders as a standalone link     │
│                                                              │
│  ────────────────────────────────────────────────────────── │
│                                                              │
│  TIER 3: AI Q&A                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ "Which age group has the highest overlap in the      │  │
│  │  Northeast region?"                         [Ask AI] │  │
│  └──────────────────────────────────────────────────────┘  │
│  → Genie generates SQL, executes, returns answer + chart   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### AI/BI Dashboard Auto-Creation

When an analysis run completes, the app can auto-create a Lakeview dashboard:
1. App calls the Lakeview Dashboard API to create a dashboard from a template
2. Template defines layout (metric cards, bar charts, pie charts) with parameterized queries
3. Queries point at the specific output tables from this run
4. Dashboard is embedded in the app or opened in a new tab
5. Optional: create a Genie space on the same tables for "Ask Genie" on the dashboard

This gives users the full power of AI/BI dashboards while keeping the entry point in the app.

---

## 2. Making the App Flexible Across Customers

### The Core Insight: Configuration Over Code

The app should never reference specific table names, column names, or data values in its core logic. Instead, it uses a **semantic mapping layer** that each customer configures once during onboarding.

### Three-Layer Architecture

```
┌──────────────────────────────────────────────────────┐
│  LAYER 3: AI ADAPTATION                               │
│  Handles the long tail. When mappings don't cover a   │
│  use case, AI infers the right approach.              │
│  • NL → SQL via Genie (works with any schema)         │
│  • AI column classifier ("this looks like an email")  │
│  • AI template generator (custom analysis from NL)    │
├──────────────────────────────────────────────────────┤
│  LAYER 2: TEMPLATE ENGINE                             │
│  Parameterized notebooks with customer-specific       │
│  values injected at runtime.                          │
│  • Templates reference semantic names, not tables     │
│  • Template marketplace for community sharing         │
│  • Custom templates (SQL editor) for advanced users   │
├──────────────────────────────────────────────────────┤
│  LAYER 1: SCHEMA MAPPING (Data Catalog)               │
│  Customer configures once: "my data → app concepts"   │
│  • Which tables contain customer/audience data        │
│  • Which columns are identifiers (email, MAID, etc.) │
│  • Which columns are attributes (age, gender, etc.)  │
│  • Which tables are partner-shared                    │
└──────────────────────────────────────────────────────┘
```

### Layer 1: Schema Mapping (The "Data Catalog" Setup)

During onboarding (or anytime from Settings), the customer maps their data to the app's semantic model:

```
┌─ Settings > Data Sources ────────────────────────────────┐
│                                                           │
│  DATA SOURCES                                             │
│                                                           │
│  Your app needs to know about your data. Map your        │
│  Unity Catalog tables to these concepts:                  │
│                                                           │
│  ── Customer / Audience Tables ──────────────────────── │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │ Table: [marketing.customers              ▼]        │  │
│  │ Description: "Primary CRM customer table"          │  │
│  │                                                     │  │
│  │ Column Mappings:                                    │  │
│  │ ┌──────────────┬────────────────┬────────────────┐ │  │
│  │ │ Your Column  │ Column Type     │ Semantic Role  │ │  │
│  │ ├──────────────┼────────────────┼────────────────┤ │  │
│  │ │ email_sha256 │ string         │ 🔑 Identifier  │ │  │
│  │ │              │                │    (Email Hash) │ │  │
│  │ │ maid         │ string         │ 🔑 Identifier  │ │  │
│  │ │              │                │    (Mobile AD)  │ │  │
│  │ │ age_band     │ string         │ 📊 Attribute   │ │  │
│  │ │              │                │    (Age Group)  │ │  │
│  │ │ gender       │ string         │ 📊 Attribute   │ │  │
│  │ │              │                │    (Gender)     │ │  │
│  │ │ ltv_score    │ float          │ 📊 Attribute   │ │  │
│  │ │              │                │    (Numeric)    │ │  │
│  │ │ zip_code     │ string         │ 📊 Attribute   │ │  │
│  │ │              │                │    (Geography)  │ │  │
│  │ └──────────────┴────────────────┴────────────────┘ │  │
│  │                                                     │  │
│  │ [+ Add Column Mapping]                              │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  [+ Add Another Table]                                    │
│                                                           │
│  ── 🤖 Auto-Detect ───────────────────────────────────── │
│  [Scan My Catalog] → AI inspects UC metadata, column     │
│  names, sample values, and suggests mappings              │
│  ─────────────────────────────────────────────────────── │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

**What gets stored (in Lakebase):**

```sql
CREATE TABLE data_source_configs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    catalog_name TEXT NOT NULL,
    schema_name TEXT NOT NULL,
    table_name TEXT NOT NULL,
    display_name TEXT,
    description TEXT,
    table_type TEXT NOT NULL,        -- 'customer' | 'transaction' | 'event' | 'partner' | 'other'
    row_count BIGINT,
    last_scanned_at TIMESTAMPTZ,
    created_by TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE column_mappings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    data_source_id UUID REFERENCES data_source_configs(id),
    column_name TEXT NOT NULL,
    data_type TEXT NOT NULL,
    semantic_role TEXT NOT NULL,      -- 'identifier' | 'attribute' | 'metric' | 'timestamp' | 'other'
    semantic_subtype TEXT,            -- For identifiers: 'email_hash' | 'maid' | 'uid2' | 'rampid' | 'phone_hash' | 'cookie' | 'custom'
                                     -- For attributes: 'age' | 'gender' | 'geography' | 'category' | 'numeric' | 'boolean' | 'custom'
    display_name TEXT,               -- Human-readable name for UI ("Age Group", "Email Hash")
    description TEXT,
    is_pii BOOLEAN DEFAULT FALSE,
    sample_values JSONB,             -- ['18-24', '25-34', '35-44', ...] for dropdowns
    created_at TIMESTAMPTZ DEFAULT now()
);
```

**How the app uses this:** When the analysis wizard shows "Select match column," it queries `column_mappings WHERE semantic_role = 'identifier'` -- it shows the customer's actual column names with their display names, regardless of what those columns are called. When the segment builder shows "Add filter," it queries `column_mappings WHERE semantic_role = 'attribute'` and renders the appropriate filter UI (dropdown for categorical, range slider for numeric, date picker for timestamp).

### AI-Powered Auto-Detection

The "Scan My Catalog" button uses the Foundation Model API to classify columns:

```python
# Pseudo-code for AI column classification
for table in unity_catalog.list_tables(catalog, schema):
    columns = unity_catalog.get_table_schema(table)
    sample = spark.table(table.full_name).limit(100).toPandas()
    
    prompt = f"""
    Classify each column in this table. For each column, determine:
    1. semantic_role: identifier, attribute, metric, timestamp, or other
    2. semantic_subtype: email_hash, maid, age, gender, geography, etc.
    3. is_pii: true/false
    
    Table: {table.full_name}
    Columns: {columns}
    Sample data (first 5 rows): {sample.head().to_dict()}
    """
    
    classification = foundation_model.predict(prompt)
    # Save to column_mappings table
```

This handles 80%+ of cases automatically. Users review and correct the AI's suggestions.

### Layer 2: Template Engine (Parameterized Notebooks)

Templates reference **semantic roles**, not specific columns:

```python
# BAD: Hardcoded column names
df_yours = spark.table("marketing.customers")
overlap = df_yours.join(df_partner, df_yours["email_sha256"] == df_partner["hashed_email"])

# GOOD: Parameterized with semantic references
df_yours = spark.table("{{your_table}}")
overlap = df_yours.join(df_partner, 
    df_yours["{{your_match_column}}"] == df_partner["{{partner_match_column}}"])
```

The wizard resolves parameters at runtime:
1. User picks "my customer table" → app looks up the actual UC table path
2. User picks "match on email hash" → app resolves to the actual column name
3. User picks "segment by age and gender" → app resolves to actual column names
4. Template is rendered with actual values and submitted to clean room

**Template registry (in Lakebase):**

```sql
CREATE TABLE analysis_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL UNIQUE,
    display_name TEXT NOT NULL,
    description TEXT,
    category TEXT DEFAULT 'general',
    
    -- Template configuration
    notebook_template TEXT NOT NULL,           -- Jinja2/Mustache template with {{params}}
    
    -- Parameter definitions (JSON Schema)
    -- This drives the wizard form rendering
    parameter_schema JSONB NOT NULL,
    /*
    Example:
    {
      "your_table": {
        "type": "table_reference",
        "label": "Your Data Source",
        "filter": {"table_type": ["customer", "transaction"]}
      },
      "your_match_column": {
        "type": "column_reference",
        "label": "Match Column",
        "depends_on": "your_table",
        "filter": {"semantic_role": "identifier"}
      },
      "segment_columns": {
        "type": "column_reference_multi",
        "label": "Segment By",
        "depends_on": "your_table",
        "filter": {"semantic_role": "attribute"},
        "optional": true
      },
      "k_anonymity": {
        "type": "integer",
        "label": "K-Anonymity Threshold",
        "default": 50,
        "min": 10,
        "max": 1000
      }
    }
    */
    
    -- Output configuration
    output_schema JSONB,                      -- Expected output columns for visualization
    /*
    Example:
    {
      "summary": {
        "columns": ["your_audience_size", "partner_audience_size", "overlap_count", "overlap_rate"],
        "visualization": "metric_cards"
      },
      "segment_breakdown": {
        "columns": ["segment_value", "overlap_count", "overlap_rate"],
        "visualization": "bar_chart",
        "per_segment_column": true
      }
    }
    */
    
    -- Dashboard template (optional)
    dashboard_template JSONB,                 -- Lakeview dashboard definition template
    
    is_system BOOLEAN DEFAULT FALSE,          -- true = shipped with app, false = user-created
    created_by TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

### Layer 3: AI Adaptation (Handles the Long Tail)

For anything the schema mappings and templates don't cover:

**Scenario 1: User has an unusual analysis need**
> "I want to see overlap by content consumption frequency, but only for users who visited in the last 7 days"

→ AI Audience Builder Agent takes the NL description, reads the column_mappings to understand available columns, generates a custom notebook, and asks user to confirm.

**Scenario 2: Column classification is ambiguous**
> Table has a column called `uid` -- is it a UID2, a UUID primary key, or something else?

→ AI classifier examines sample values, column statistics, and neighboring columns to make a probabilistic determination. Presents to user: "This looks like a UID2 identifier (82% confidence). Is that right?"

**Scenario 3: Customer wants a completely custom analysis**
> "Run a propensity model to predict which overlapping users are most likely to convert"

→ AI generates a custom ML notebook using MLflow, trained on the overlap data, with the propensity scores written back as an output table.

---

## 3. Identity Graph: Handling Schema Diversity

### The Problem

Identity columns differ wildly across customers:

| Customer A | Customer B | Customer C |
|---|---|---|
| `email_sha256` | `hashed_email` | `hem` |
| `mobile_ad_id` | `maid` | `device_id` |
| `uid2` | `unified_id` | `ttd_id` |
| `customer_id` | `entity_id` | `profile_id` |

### The Solution: Semantic Identity Types

The app defines a fixed set of **identity types** that map to any column name:

```sql
-- Pre-defined identity types (seeded with app)
CREATE TABLE identity_types (
    id TEXT PRIMARY KEY,              -- 'email_hash_sha256' | 'email_hash_md5' | 'maid' | 'uid2' | 'rampid' | 'phone_hash' | 'cookie' | 'ip_hash' | 'custom'
    display_name TEXT NOT NULL,       -- 'Email Hash (SHA-256)'
    description TEXT,
    hash_algorithm TEXT,              -- 'sha256' | 'md5' | 'none' | 'custom'
    normalization_rules JSONB,        -- {"lowercase": true, "trim": true, "remove_dots": false}
    compatible_partners JSONB,        -- ["liveramp", "ttd", "epsilon"] -- which ID resolution providers accept this
    privacy_level TEXT DEFAULT 'pseudonymous'  -- 'pseudonymous' | 'anonymous' | 'direct_pii'
);

-- Seed data
INSERT INTO identity_types VALUES
    ('email_hash_sha256', 'Email Hash (SHA-256)', 'SHA-256 hash of normalized email', 'sha256', '{"lowercase": true, "trim": true}', '["liveramp", "ttd", "epsilon", "acxiom"]', 'pseudonymous'),
    ('email_hash_md5', 'Email Hash (MD5)', 'MD5 hash of normalized email', 'md5', '{"lowercase": true, "trim": true}', '["liveramp"]', 'pseudonymous'),
    ('maid', 'Mobile Advertising ID', 'IDFA or GAID', 'none', '{"lowercase": true}', '["liveramp", "ttd"]', 'pseudonymous'),
    ('uid2', 'Unified ID 2.0', 'The Trade Desk UID2', 'none', '{}', '["ttd"]', 'pseudonymous'),
    ('rampid', 'LiveRamp RampID', 'LiveRamp deterministic ID', 'none', '{}', '["liveramp"]', 'pseudonymous'),
    ('phone_hash_sha256', 'Phone Hash (SHA-256)', 'SHA-256 hash of E.164 phone', 'sha256', '{"e164_normalize": true}', '["ttd", "liveramp"]', 'pseudonymous'),
    ('cookie_id', 'Cookie ID', 'Third-party cookie identifier', 'none', '{}', '[]', 'pseudonymous'),
    ('custom', 'Custom Identifier', 'Customer-defined identifier', 'custom', '{}', '[]', 'pseudonymous');
```

### How It Works in Practice

**During onboarding (Flow 1 / Settings):**

```
Column: email_sha256
AI detected: 🔑 Identifier → Email Hash (SHA-256) [92% confidence]
               Reason: column name contains "sha256", values are 64-char hex strings
               
[✓ Confirm]  [Change Type ▼]  [Skip]
```

**During analysis configuration (Flow 3):**

```
Match Configuration:

Your identifier:     [Email Hash (SHA-256) ▼]   → column: email_sha256
Partner identifier:  [Email Hash (SHA-256) ▼]   → column: hashed_email

✅ Compatible: Both use SHA-256 email hashes. Direct match.
```

Or with identity resolution needed:

```
Your identifier:     [Email Hash (SHA-256) ▼]   → column: email_sha256  
Partner identifier:  [Mobile Ad ID (MAID)  ▼]   → column: device_id

⚠️ Different ID types. Identity resolution required to match.
Choose a resolution provider:
  ○ UID2 (free, via Clean Rooms)
  ○ LiveRamp RampID (best match rates, paid)
  ○ Hightouch AIR (in-warehouse)
  
Estimated match rate: ~45-55% (email → MAID via LiveRamp)
```

**During activation (Flow 5):**

```
Activating to: The Trade Desk

Your audience identifiers:
  ✅ email_hash_sha256 → Can convert to UID2 via Clean Rooms
  ✅ maid → Direct activation supported
  
Estimated total reach: 62% of audience (email) + 28% (MAID) = ~78% combined
```

### Cross-Customer Identity Consistency

The key insight: **the identity_types table is the same for every customer**. What differs is which columns in their schema map to which identity types. This mapping is stored in `column_mappings.semantic_subtype`.

When two parties collaborate in a clean room, the app checks compatibility:
1. Look up Party A's identifier type for their match column
2. Look up Party B's identifier type for their match column
3. If same type → direct join
4. If different types → suggest identity resolution, show compatibility matrix

---

## 4. Custom Analysis & Templates: User-Created Flexibility

### Users Can Create Their Own Templates

Beyond the system templates (Audience Overlap, Match Rate, etc.), power users can create custom templates:

```
┌─ Settings > Templates > New Template ────────────────────┐
│                                                           │
│  Create Custom Analysis Template                          │
│                                                           │
│  Name: [Conversion Attribution              ]             │
│  Description: [Measure ad exposure → purchase conversion] │
│  Category: [AdTech ▼]                                     │
│                                                           │
│  ── Parameters ──                                         │
│  Define what users configure when using this template:    │
│                                                           │
│  [+ Add Parameter]                                        │
│  ┌──────────────┬────────────────┬────────────────────┐  │
│  │ Name         │ Type           │ Label              │  │
│  │ exposure_tbl │ table_reference│ "Ad Exposure Table"│  │
│  │ conversion_tbl│table_reference│ "Conversion Table" │  │
│  │ lookback_days│ integer        │ "Lookback Window"  │  │
│  │ match_col    │ column_ref     │ "Match Column"     │  │
│  └──────────────┴────────────────┴────────────────────┘  │
│                                                           │
│  ── Notebook Code ──                                      │
│  ┌────────────────────────────────────────────────────┐  │
│  │ # Use {{parameter_name}} for user-configured values│  │
│  │ exposures = spark.table("{{exposure_tbl}}")        │  │
│  │ conversions = spark.table("{{conversion_tbl}}")    │  │
│  │ ...                                                 │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ── Or use AI ──                                          │
│  🤖 "Describe the analysis and I'll generate the code"   │
│  ┌────────────────────────────────────────────────────┐  │
│  │ "Join ad exposure data with conversion data on     │  │
│  │  user ID within a configurable lookback window.    │  │
│  │  Calculate conversion rate by campaign and channel."│  │
│  │                                         [Generate] │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  [Save as Draft]                    [Save & Publish]      │
└───────────────────────────────────────────────────────────┘
```

### Template Marketplace (Phase 4)

Eventually, customers can **share templates** with the community:
- Publish templates to the Databricks Marketplace
- Browse templates by vertical (AdTech, Healthcare, FSI)
- Install with one click
- Templates reference semantic roles, so they work across any schema

---

## 5. Putting It All Together: The Customer-Agnostic Experience

### What a Customer Does on Day 1

1. **Deploy the app** from Databricks Marketplace (one-click install)
2. **Run "Scan My Catalog"** → AI auto-detects tables, classifies columns, suggests identity types
3. **Review and confirm mappings** (~10 minutes for a typical schema)
4. **Add first partner** (sharing identifier)
5. **Run first analysis** using a built-in template (Audience Overlap)

### What Makes This Work Without Per-Customer Customization

| Challenge | Solution |
|---|---|
| Different table names | Schema mapping layer (data_source_configs) |
| Different column names | Column mappings with semantic roles (column_mappings) |
| Different identity types | Standardized identity_types with per-customer column mapping |
| Different analysis needs | Parameterized templates + custom template builder + AI generation |
| Different data models (star, OBT, etc.) | Templates reference mapped tables; AI handles complex joins |
| Different privacy requirements | Configurable privacy settings per clean room (k-anon, DP thresholds) |
| Different activation destinations | Pluggable activation layer (Hightouch covers 250+) |
| Unusual/custom analyses | AI Adaptation layer generates custom notebooks from NL |

### The Configuration Hierarchy

```
┌─ App Defaults (same for everyone) ──────────────────────┐
│  • Identity types (email_hash, maid, uid2, ...)          │
│  • System templates (Audience Overlap, Match Rate, ...)  │
│  • Privacy presets (low/medium/high sensitivity)         │
│  • UI layout and flows                                    │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─ Customer Configuration (set once) ────────────────┐ │
│  │  • Data source mappings (tables → semantic types)   │ │
│  │  • Column mappings (columns → semantic roles)       │ │
│  │  • Partner definitions                              │ │
│  │  • Default privacy thresholds                       │ │
│  │  • Preferred identity resolution provider           │ │
│  │  • Activation destination configs                   │ │
│  └────────────────────────────────────────────────────┘ │
│                                                           │
│  ┌─ User Preferences (per user) ─────────────────────┐  │
│  │  • Favorite tables / recent analyses                │  │
│  │  • Dashboard layout preferences                     │  │
│  │  • Notification settings                            │  │
│  │  • Theme (light/dark)                               │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌─ Per-Analysis Configuration (each run) ───────────┐  │
│  │  • Selected tables and columns                      │  │
│  │  • Template parameters                              │  │
│  │  • Privacy thresholds                               │  │
│  │  • Output format                                    │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

---

## 6. Updated Lakebase Schema Additions

```sql
-- Add to Phase 1 schema:

-- Data source configuration (customer maps their UC tables)
CREATE TABLE data_source_configs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    catalog_name TEXT NOT NULL,
    schema_name TEXT NOT NULL,
    table_name TEXT NOT NULL,
    full_name TEXT GENERATED ALWAYS AS (catalog_name || '.' || schema_name || '.' || table_name) STORED,
    display_name TEXT,
    description TEXT,
    table_type TEXT NOT NULL DEFAULT 'other',
    estimated_row_count BIGINT,
    last_scanned_at TIMESTAMPTZ,
    is_active BOOLEAN DEFAULT TRUE,
    created_by TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE(catalog_name, schema_name, table_name)
);

-- Column semantic mappings
CREATE TABLE column_mappings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    data_source_id UUID REFERENCES data_source_configs(id) ON DELETE CASCADE,
    column_name TEXT NOT NULL,
    data_type TEXT NOT NULL,
    semantic_role TEXT NOT NULL,         -- 'identifier' | 'attribute' | 'metric' | 'timestamp' | 'other'
    semantic_subtype TEXT,              -- 'email_hash_sha256' | 'maid' | 'age' | 'gender' | etc.
    display_name TEXT,
    description TEXT,
    is_pii BOOLEAN DEFAULT FALSE,
    sample_values JSONB,               -- for dropdown rendering
    value_count BIGINT,                -- cardinality
    null_percentage NUMERIC(5,2),
    ai_confidence NUMERIC(3,2),        -- 0.00-1.00, how confident AI was in classification
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE(data_source_id, column_name)
);

-- Identity types (seeded, rarely changes)
CREATE TABLE identity_types (
    id TEXT PRIMARY KEY,
    display_name TEXT NOT NULL,
    description TEXT,
    hash_algorithm TEXT,
    normalization_rules JSONB DEFAULT '{}',
    compatible_partners JSONB DEFAULT '[]',
    compatible_destinations JSONB DEFAULT '[]',
    privacy_level TEXT DEFAULT 'pseudonymous',
    sort_order INTEGER DEFAULT 100
);

-- Customer-level settings
CREATE TABLE app_settings (
    key TEXT PRIMARY KEY,
    value JSONB NOT NULL,
    description TEXT,
    updated_by TEXT,
    updated_at TIMESTAMPTZ DEFAULT now()
);
-- Example settings:
-- 'default_k_anonymity': {"value": 50}
-- 'preferred_identity_provider': {"value": "uid2"}
-- 'default_cloud': {"value": "aws"}
-- 'default_region': {"value": "us-east-1"}
```

---

## 7. Phase Impact

| Phase | Flexibility Feature |
|---|---|
| **Phase 1** | Schema mapping UI, AI auto-detect (basic), column_mappings table, parameterized templates, identity types |
| **Phase 2** | AI column classification (advanced), NL template generation, Genie on any mapped table, segment builder using mapped attributes |
| **Phase 3** | AI/BI dashboard auto-creation, template marketplace, cross-identity resolution with compatibility matrix |
| **Phase 4** | Template sharing/marketplace, automated schema drift detection, AI-managed configuration |
