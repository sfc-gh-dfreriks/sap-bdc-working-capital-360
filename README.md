# SAP BDC Working Capital 360

A reference implementation of an SAP **Working Capital Insights**–style application on Snowflake, built on SAP Business Data Cloud (BDC) data products shared zero-copy via **BDC Connect for Snowflake**. It follows the same pattern as the Finance, Spend, Sales, People and Supply Chain 360 apps.

> **KPI glossary.** **DSO**, Days Sales Outstanding: how long customers take to pay. **DPO**, Days Payables Outstanding: how long we take to pay suppliers. **DIO**, Days Inventory Outstanding: how long stock sits before it is sold. **CCC**, Cash Conversion Cycle = DSO + DIO − DPO: the number of days cash is tied up between paying suppliers and collecting from customers. Lower is better.

- **Pages:** Ask Cortex, Executive Dashboard (opens first; DSO / DPO / DIO / CCC), Cash & Liquidity (bank balances and a 13-week forecast), Accounts Receivable (aging, overdue, disputes, dunning), Accounts Payable (DPO, on-time rate, discounts captured and lost), Early Payment & Supply Chain Finance, Inventory, Working Capital Opportunities, and BDC Sources & Lineage. The app opens on the Executive Dashboard.
- **Ask Cortex:** **Ask Cortex** is the first sidebar item, and every data page has an "Ask Cortex about <page>" button under its header with two suggested questions. The server gathers live facts for that page from the app's own tables and asks Snowflake Cortex (`AI_COMPLETE`, default model `claude-sonnet-4-5`, override with `CORTEX_MODEL`) for a short markdown analysis. It runs as a background job (`POST /api/ask-cortex`, then `GET /api/ask-cortex/:id` polled every 2 s). The `SAP_WORKING_CAPITAL_ANALYST` Cortex Agent is used from Snowflake CoWork; the app has no separate agent page.
- **Early-payment levers:** the Early Payment & Supply Chain Finance page models SAP Taulia–style dynamic discounting and supply chain finance (SCF).

## Live
- **Public demo (static, GitHub Pages):** https://sfc-gh-dfreriks.github.io/sap-bdc-working-capital-public/
- **Native App (SPCS):** `WORKING_CAPITAL_360_APP`, internal listing `WORKING_CAPITAL_360_ORG` (region-scoped, one install per region). Users get the app role `APP_PUBLIC` through the access role `WORKING_CAPITAL_360_APP_USERS`, created on first use by the `provision-360-access` skill.
  - North America: https://eszht4-sfsenorthamerica-dfreriks-aws1-w2.snowflakecomputing.app
  - EMEA: https://ib3ite-sfseeurope-dfreriks-eu-demo.snowflakecomputing.app
  - APAC: https://ibhbbd-sfseapac-sap-data-product-demo.snowflakecomputing.app
- **Data share:** internal listing `SAP_BDC_WORKING_CAPITAL_360_DEMO` in all three regions (analytics tables, semantic view and Cortex Agent).
- **Docs:** `docs/ARCHITECTURE.md`, `docs/INSTALL.md`, `docs/DEMO_GUIDE.md`, `docs/USE_CASES.md`, `docs/SAP_Working_Capital_360_Demo_Guide.pptx`

## Architecture (medallion)

```
L0  SAP_BDC_DEMO_*  (BDC Connect zero-copy shares: Entry View Journal Entry, Supplier Invoice,
                     Billing Document, Payment Terms, Collections, Dispute Case, Promise To Pay,
                     Cash Flow, Bank Account, House Bank, Physical Inventory Document)
L1  SAP_WORKING_CAPITAL_360.SAP_BDC_L1   passthrough views
L2  SAP_WORKING_CAPITAL_360.ANALYTICS    DT_AR_ITEMS, DT_AP_ITEMS, DT_MONTHLY_FLOWS, DT_INVENTORY_MONTHLY,
                                         DT_WC_MONTHLY_KPI, DT_CASH_FORECAST (dynamic tables),
                                         DT_BANK_BALANCE_WEEKLY, DIM_*, V_WC_OPPORTUNITIES
SEM SAP_WORKING_CAPITAL_360.SEMANTIC.SAP_WORKING_CAPITAL_360_ANALYTICS  (semantic view)
AI  SAP_WORKING_CAPITAL_360.AGENTS.SAP_WORKING_CAPITAL_ANALYST          (Cortex Agent)
APP React + Express (working_capital_360_react, 3010/5185) → SPCS Native App WORKING_CAPITAL_360_APP
```

**Data honesty:**
- **Real BDC data:** AR and AP invoices, amounts and dates come from real BDC journal lines. AR invoices are the customer debit lines of Entry View Journal Entry; AP invoices are the supplier credit lines.
- **Demo enrichment:** these fields are filled deterministically and flagged `IS_DEMO_ENRICHMENT`:
  - payment terms and payment behaviour
  - early-pay programs
  - inventory
  - bank balances
  - partner names

  The demo tenant leaves the due, clearing and terms fields empty, which is why they are enriched. See `sql/01_l0_sources.md`.
- **Currency:** all KPI amounts are in USD at fixed illustrative FX rates.
- **Known effect:** AP volume in the tenant is about 3× AR, so net working capital is negative.

## Deploy (US, `dfreriksdemo`)

```bash
python3 scripts/run_sql.py sql/02_l1_curated_views.sql
python3 scripts/run_sql.py sql/03_l2_analytics_enrichment.sql
python3 scripts/run_sql.py sql/04_semantic_view.sql
python3 scripts/run_sql.py sql/05_cortex_agent.sql
# Native App
python3 scripts/migrate_data.py --target dfreriksdemo --mode local --warehouse LOAD_WH
bash scripts/build_and_push.sh          # builds service/app (React + Express) image working_capital_360:latest
python3 scripts/deploy_native_app.py    # WORKING_CAPITAL_360_PKG → WORKING_CAPITAL_360_APP
python3 scripts/create_org_listing.py   # WORKING_CAPITAL_360_ORG (internal marketplace)
```

`scripts/run_sql.py` uses the key-pair entry in `~/.snowflake/connections.toml`. It works around a stale `snow` CLI session cache.

## Presales kit

The kit is published in [`presales_kit/`](presales_kit/) (10 files; all data is synthetic). The builders write to
`~/Documents/SAP/Presales_Kits/Working_Capital_360_Presales_Kit/`; copy the result into `presales_kit/` and commit after a rebuild.

| File | What it is |
|---|---|
| [`00_Presales_Overview.pptx`](presales_kit/00_Presales_Overview.pptx) | Overview deck for the customer conversation |
| [`00_START_HERE.docx`](presales_kit/00_START_HERE.docx) | What is in the kit and the order to use it |
| [`01_Management_Summary.docx`](presales_kit/01_Management_Summary.docx) | One-page business summary |
| [`02_Demo_Scripts_by_Persona.docx`](presales_kit/02_Demo_Scripts_by_Persona.docx) | Click-by-click demo scripts for each persona |
| [`03_SE_Quick_Start.docx`](presales_kit/03_SE_Quick_Start.docx) | Get the demo running fast |
| [`05_Architecture_and_Install.docx`](presales_kit/05_Architecture_and_Install.docx) | Architecture and installation detail |
| [`06_Setup_and_Access.docx`](presales_kit/06_Setup_and_Access.docx) | Accounts, the Native App listing and access |
| [`07_SAP_Working_Capital_360_Demo_Guide.pptx`](presales_kit/07_SAP_Working_Capital_360_Demo_Guide.pptx) | Demo guide deck |
| [`SAP_Working_Capital_360_Demo.pptx`](presales_kit/SAP_Working_Capital_360_Demo.pptx) | Demo deck |
| [`SAP_Working_Capital_360_Walkthrough.mp4`](presales_kit/SAP_Working_Capital_360_Walkthrough.mp4) | Narrated walkthrough video |

## Usage attribution

Every Snowflake session the Native App opens is tagged, so its use can be tracked in the account's own query history.
The server (`service/app/server/src/services/snowflake.ts`) runs `ALTER SESSION SET QUERY_TAG` on connect with:

```json
{"wm":"sf_solutions","uc":"sap_working_capital_360","v":"V1","dep":"native_listing","cmp":"app_server"}
```

`uc` names the app, `dep` the deployment (`native_listing` inside the Native App) and `cmp` the component. The agent `SAP_WORKING_CAPITAL_ANALYST` and the `SAP_WORKING_CAPITAL_360` database also
carry the object tag `MFG_ADMIN.USAGE.WC_USE_CASE`, which covers work without a session tag (dynamic-table refreshes,
agent calls from Snowflake CoWork). To see usage:

```sql
SELECT DATE_TRUNC(day, START_TIME)::DATE AS day, COUNT(*) AS queries, COUNT(DISTINCT USER_NAME) AS users
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE TRY_PARSE_JSON(QUERY_TAG):uc::STRING = 'sap_working_capital_360'
  AND START_TIME >= DATEADD(day, -30, CURRENT_TIMESTAMP())
GROUP BY 1 ORDER BY 1;
```

The tag is attribution, not enforcement, and `ACCOUNT_USAGE` lags by up to about 45 minutes.

## Related folders
- `../working_capital_360_react`: local dev app (server 3010, client 5185)
- `../working-capital-360-public`: static GitHub Pages build
- `~/Documents/SAP/Presales_Kits/Working_Capital_360_Presales_Kit`: presales deliverables (`tools/build_*.py`)
