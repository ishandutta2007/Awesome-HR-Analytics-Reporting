# Awesome-HR-Analytics-Reporting

# Top HR Analytics & Reporting Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on People Analytics, Headcount & Turnover Forecasting, Dynamic Org Charts, Compensation & DEIB Reporting, Employee Pulse Surveys & Governed HR Data Warehouses*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **HR Analytics & Reporting**. These platforms unify HRIS, payroll, ATS recruiting, performance reviews, and employee engagement surveys into governed workforce intelligence—delivering executive headcount dashboards, voluntary/involuntary attrition forecasts, compensation equity audits, interactive org charts, and continuous eNPS/pulse sentiment tracking.

**Examples** include Paycom HR Analytics and Reporting, Visier, ChartHop, One Model, Crunchr, Culture Amp, Orgnostic (Culture Amp), Workday Prism Analytics, SplashBI (SplashHR), and Workday Peakon Employee Voice (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted people-analytics BI & semantic layers (`Apache Superset`, `Metabase`, `Lightdash`, `Cube`, `Evidence`, `Frappe Insights`), HRIS/HCM reporting & dynamic org-chart tools (`Frappe HR`, `Horilla HR`, `MintHCM`, `d3-org-chart`, `OrangeHRM`), employee engagement & pulse survey platforms (`Formbricks`, `LimeSurvey`), and people-science ML/survival & data pipelines (`lifelines`, `Fairlearn`, `SHAP`, `Airbyte`, `dlt`) — ideal for people-analytics leaders, HRIS analysts, data scientists, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Paycom HR Analytics and Reporting](https://paycom.com)**  
  Single-database HCM reporting and analytics suite offering real-time turnover insights, compensation dashboards, labor-cost breakdowns, executive report builders, and automated compliance filings.

- **[Visier](https://visier.com)**  
  Enterprise people analytics platform delivering pre-built workforce data models, AI-driven attrition risk predictions, compensation equity analysis, and headcount planning.

- **[ChartHop](https://charthop.com)**  
  Dynamic org-chart, headcount planning, and people analytics platform uniting live HRIS/ATS visualizations, compensation review cycles, and scenario modeling.

- **[One Model](https://onemodel.co)**  
  Enterprise people data orchestration and analytics platform automating HRIS data ingestion, governed metric definitions, and explainable machine-learning workforce forecasts.

- **[Crunchr](https://crunchr.com)**  
  Self-service people analytics and strategic workforce planning solution offering intuitive dashboards for retention, diversity/DEIB, skills intelligence, and org design.

- **[Culture Amp](https://cultureamp.com)**  
  Employee experience and people analytics platform combining scientifically validated engagement surveys, 360-degree performance reviews, and benchmarked retention analytics.

- **[Orgnostic (Culture Amp)](https://cultureamp.com)**  
  People analytics platform connecting HRIS, ATS, and survey systems into automated executive dashboards tracking hiring velocity, onboarding health, and turnover drivers.

- **[Workday Prism Analytics](https://workday.com)**  
  Self-service enterprise data hub and analytics engine blending external operational/financial data directly with Workday HCM records for unified workforce reporting.

- **[SplashBI (SplashHR)](https://splashbi.com)**  
  People analytics and pre-built HR reporting suite providing out-of-the-box dashboards and connectors for Oracle HCM, Workday, ADP, and SAP SuccessFactors.

- **[Workday Peakon Employee Voice](https://workday.com)**  
  Continuous employee listening and sentiment analytics platform using natural-language processing and real-time benchmarks to measure engagement, burnout, and retention risk.

## Open-Source GitHub Projects

- **[Apache Superset (`apache/superset`)](https://github.com)**  
  Apache-2.0 enterprise data exploration and BI platform featuring 40+ interactive chart types, Row-Level Security (RLS) for department managers, SQL Lab, and executive people-analytics dashboards.

- **[Metabase (`metabase/metabase`)](https://github.com)**  
  AGPL-3.0 self-service BI and reporting platform enabling HR business partners to build drill-through headcount, turnover, and recruiting funnel dashboards without writing SQL.

- **[Lightdash (`lightdash/lightdash`)](https://github.com)**  
  MIT-licensed open-source Looker alternative built natively on dbt allowing people-analytics engineers to define governed HR metrics in YAML and expose self-service dashboards.

- **[Frappe HR (`frappe/hrms`) & Frappe Insights (`frappe/insights`)](https://github.com)**  
  GPL-3.0 / AGPL-3.0 100% open-source HR suite paired with Frappe Insights BI offering interactive org charts, recruitment funnel analytics, attendance heatmaps, and payroll cost reports.

- **[Horilla HR (`horilla/horilla-hr`)](https://github.com)**  
  LGPL-2.1 self-hosted Django HRMS featuring built-in HR analytics dashboards tracking recruitment pipelines, employee turnover, leave trends, attendance, and performance OKRs.

- **[Formbricks (`formbricks/formbricks`)](https://github.com)**  
  AGPL-3.0 modern open-source experience and survey platform (Culture Amp / Peakon pulse alternative) supporting anonymous eNPS, onboarding, and exit surveys with automated analytics.

- **[LimeSurvey (`LimeSurvey/LimeSurvey`)](https://github.com)**  
  GPL-2.0 enterprise-proven open-source survey and statistical analysis suite used for large-scale 360-degree feedback, employee engagement, and organizational climate studies.

- **[d3-org-chart (`bumbeishvili/org-chart`)](https://github.com)**  
  MIT-licensed highly customizable D3.js organizational chart library powering interactive, zoomable, searchable hierarchy and span-of-control visualizations (ChartHop-style UIs).

- **[Cube (`cube-js/cube`)](https://github.com)**  
  Apache-2.0 open-source semantic layer and headless BI API centralizing governed people-analytics metric definitions, role-based access rules, and pre-aggregation caching.

- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  
  MIT-licensed BI-as-code framework turning SQL queries and Markdown into reproducible monthly board-level People & Compensation reports powered by DuckDB WASM.

- **[lifelines (`CamDavidsonPilon/lifelines`)](https://github.com)**  
  MIT-licensed Python survival analysis library widely used by people-analytics data scientists to model employee tenure, Kaplan-Meier retention curves, and Cox proportional-hazards attrition risk.

- **[Fairlearn (`fairlearn/fairlearn`)](https://github.com)**  
  MIT-licensed Python toolkit created at Microsoft for assessing and mitigating demographic fairness and bias in compensation equity, promotion, and hiring models.

- **[SHAP (`shap/shap`)](https://github.com)**  
  MIT-licensed explainable AI library quantifying feature contributions (e.g., tenure, manager changes, compa-ratio) in employee attrition and performance models.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  
  ELv2 / MIT open-source ELT platform syncing incremental data from BambooHR, Workday, Greenhouse, Lever, Gusto, and ADP into PostgreSQL, Snowflake, or DuckDB for unified HR reporting.

- **[dlt - data load tool (`dlt-hub/dlt`)](https://github.com)**  
  Apache-2.0 lightweight Python ELT library enabling people-analytics teams to ingest HRIS, ATS, and survey APIs with automatic schema evolution and state tracking.

- **[MintHCM (`minthcm/minthcm`)](https://github.com)**  
  GPL-3.0 open-source Human Capital Management system featuring competency/skills gap reporting, recruitment velocity metrics, time utilization, and HR analytical reports.

- **[Wren AI (`Canner/WrenAI`)](https://github.com)**  
  AGPL-3.0 open-source GenBI semantic Text-to-SQL engine enabling HR leaders to ask natural-language workforce questions safely over governed HR data warehouses.

### Additional Strong Open-Source Options

- **[dbt-core (`dbt-labs/dbt-core`)](https://github.com)** for transforming raw HRIS, ATS, and survey tables into clean, tested dimensional people-analytics data marts (`dim_employees`, `fact_attrition`).
- **[DuckDB (`duckdb/duckdb`)](https://github.com)** for running fast, local in-process SQL analytics over exported HRIS Parquet/CSV snapshots without heavy warehouse infrastructure.
- **[Presidio (`microsoft/presidio`)](https://github.com)** for automatically anonymizing and pseudonymizing employee PII (names, IDs, emails) before feeding HR datasets into BI tools or ML models.
- **[OrangeHRM Open Source (`orangehrm/orangehrm`)](https://github.com)** for customizable PIM employee demographic reports, leave balance summaries, attendance logs, and audit trails.
- **[Grafana (`grafana/grafana`)](https://github.com)** for real-time operational people-ops dashboards tracking helpdesk SLAs, recruiting velocity, and attendance trends.
