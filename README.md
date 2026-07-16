# Platform-Cost-Optimization-Agent (ArisData)

Platform Cost Optimization Agent (ArisData) is a native application that enables platform engineering and FinOps teams to monitor, analyze, and optimize Snowflake warehouse spend at scale using Cortex AI. It provides an interactive Streamlit dashboard with closed-loop monitoring and human-in-the-loop controls for cost governance.

---

## Application Features

### Real-Time Cost Dashboard
- Six KPI metrics: 30-day credits, average daily burn, peak day, idle warehouses, oversized count, governance coverage
- Daily credit burn trend chart with interactive timeline
- Warehouse sizing distribution visualization
- Color-coded badge system for instant status recognition

### Warehouse Rightsizing Engine
- Automated classification of warehouses: IDLE, OVERSIZED, UNDERSIZED, RIGHT-SIZED
- 30-day rolling utilization analysis with configurable thresholds
- Concurrency-based size recommendations using query load history
- SQL generation for rightsizing actions (ALTER WAREHOUSE statements)

### Human-in-the-Loop Action Queue
- Prioritized action items with severity indicators (High / Medium)
- One-click Approve / Reject workflow for each recommendation
- Generated SQL previewed before any decision
- Estimated savings per action (credits/month)
- Full audit trail of all human decisions

### Per-User Credit Limit Management
- Configure monthly credit budgets per user with alert thresholds
- Enforcement actions: NOTIFY, SUSPEND_QUERIES, REDUCE_WAREHOUSE
- Real-time usage vs. limit tracking with OK / WARNING / EXCEEDED status
- Bulk update capability for multiple users simultaneously

### Resource Governance Audit
- Resource monitor coverage analysis across all warehouses
- Auto-suspend health check (disabled, too high, OK)
- Concurrency-fit analysis comparing actual load to warehouse size
- Automated monitor creation SQL for ungoverned warehouses

### AI-Powered Spend Narrative
- Executive summary generation using Snowflake Cortex AI (claude-4-sonnet)
- Three-sentence burn rate, projected outcome, and recommended action
- Budget projection: ON_TRACK, AT_RISK, or OVER_BUDGET classification

---

## Prerequisites

- The application requires the following account-level privileges (requested automatically on launch):
  - CREATE DATABASE
  - CREATE WAREHOUSE
  - MANAGE WAREHOUSES
  - IMPORTED PRIVILEGES ON SNOWFLAKE DB

- Since the application uses Cortex AI functions, execute the following command once using the **ACCOUNTADMIN** role:

      GRANT DATABASE ROLE SNOWFLAKE.CORTEX_USER TO APPLICATION "<application_database_name>";

- If you encounter model-related issues, execute the following command using the **ACCOUNTADMIN** role:

      ALTER ACCOUNT SET CORTEX_ENABLED_CROSS_REGION = 'AWS_APJ, AWS_EU, AWS_US, AZURE_EU, AZURE_US, GCP_US';

---

## Setup Guide

The application automatically creates all required objects during installation via the setup script. After installation, populate your data:

### Step 1: Verify Installation
The setup script creates the following schemas and objects:
- **Schema:** RAW (5 tables mirroring ACCOUNT_USAGE)
- **Schema:** CONFIG (5 configuration tables)
- **Schema:** ANALYTICS (5 computed views + 2 tool-supporting views)
- **Schema:** TOOLS (3 stored procedures)
- **Streamlit:** Cost Optimization Dashboard (launches automatically)

### Step 2: Populate RAW Tables
Load data from your Snowflake ACCOUNT_USAGE views into the RAW schema:

| RAW Table | Source |
|-----------|--------|
| RAW.QUERY_HISTORY | SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY |
| RAW.WAREHOUSE_METERING_HISTORY | SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY |
| RAW.RESOURCE_MONITORS | SNOWFLAKE.ACCOUNT_USAGE.RESOURCE_MONITORS |
| RAW.WAREHOUSE_CONFIG | SHOW WAREHOUSES output |
| RAW.WAREHOUSE_LOAD_HISTORY | SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY |

### Step 3: Configure Cost Governance
Populate the CONFIG tables with your organization's settings:

| CONFIG Table | Purpose |
|--------------|---------|
| CONFIG.ROLE_TEAM_MAP | Maps Snowflake roles to teams and cost centers |
| CONFIG.MONTHLY_CREDIT_BUDGET | Monthly budget targets by fiscal month |
| CONFIG.WAREHOUSE_SETTINGS | Warehouse inventory with size, auto-suspend, and monitor assignments |
| CONFIG.USER_CREDIT_LIMITS | Per-user monthly credit caps and enforcement actions |
| CONFIG.WAREHOUSE_BUDGET_MAP | Per-warehouse budget allocations and owning teams |

### Step 4: Validate Analytics
Once RAW and CONFIG tables are populated, the ANALYTICS views compute automatically:
- Warehouse daily metrics and utilization percentages
- Rightsizing candidates with IDLE / OVERSIZED / UNDERSIZED classifications
- User credit usage vs. configured limits
- Monthly spend projections against budget

---

## Using the Application

Once setup is complete, the Streamlit dashboard provides five tabs:

### Tab 1: Dashboard
- View real-time KPI metrics for your Snowflake estate
- Monitor daily credit burn trends and sizing distribution
- Review warehouse configuration and rightsizing candidates at a glance

### Tab 2: Action Queue
- Review prioritized optimization recommendations
- Filter by status (PENDING / APPROVED / REJECTED) and type
- Approve or reject each action with one click
- View generated SQL and estimated savings before deciding

### Tab 3: Credit Limits
- Monitor per-user credit consumption vs. configured limits
- Add new users, update existing limits, or bulk-update multiple users
- Track EXCEEDED / WARNING / OK status in real time

### Tab 4: Execution Log
- Full audit trail of all approve/reject decisions
- Timestamp, action type, warehouse, and decision recorded
- View all approved SQL statements ready for manual execution
- Advisory Mode: approved actions are NOT auto-executed

### Tab 5: Agent Chat
- Query the Spend Narrative tool for executive summaries
- Ask natural language questions about cost, spend, and budgets
- Quick-start buttons for common FinOps questions

### How It Works
1. RAW tables receive warehouse metering, query history, and monitor data
2. ANALYTICS views compute utilization, rightsizing, governance, and projections
3. The Streamlit dashboard presents findings as actionable recommendations
4. Users approve or reject actions via the human-in-the-loop queue
5. Approved SQL is surfaced for manual execution — never auto-executed
6. The TOOLS procedures generate remediation SQL and AI-powered narratives

---

## Recommendations and Best Practices

- Refresh RAW tables daily for accurate rightsizing recommendations
- Configure MONTHLY_CREDIT_BUDGET at the start of each fiscal month
- Set USER_CREDIT_LIMITS for all active users to enable consumption alerts
- Use ALERT_THRESHOLD_PCT of 75% (default) for early warning before limits are hit
- Review the Action Queue weekly to address IDLE and OVERSIZED warehouses
- Start with NOTIFY enforcement before enabling SUSPEND_QUERIES
- Populate ROLE_TEAM_MAP completely to enable accurate team-level chargeback
- Use the Execution Log as an audit trail for change management compliance

---

## About ArisData

ArisData is a Snowflake services firm that designs, builds, and operates modern data platforms that deliver clear dashboards, AI-ready insights, and measurable cost control so teams can make faster decisions with trusted data.

---

## Contact

Phone: +1 (832) 856-7222
Email: info@arisdata.ai
Address: 26077 Nelson Way, Houston, Texas 77494, US

---

Thank you for selecting the ArisData Platform Cost Optimization Agent. We are committed to delivering secure, scalable, and high-performance data solutions that drive measurable business value.


