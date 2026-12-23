# Hi, I'm Mostafa 👋

I'm a senior Business Intelligence developer based in Tehran, with 6+ years of building BI for high-traffic data. I work on the whole path from the source database to the dashboard: the pipelines, the data model, the measures and the report people open every morning. I'm not tied to one vendor: I work across several stacks and pick the one that fits the job.

When I solve a problem that other BI teams are likely to have, I turn the solution into an open-source project. Each one is built and tested on real work, then rebuilt on synthetic data so anyone can run it. The code is MIT-licensed: use it, change it and tell me what is missing.

## My stacks

| Stack | Tools |
|---|---|
| **Microsoft BI** | SQL Server (T-SQL, Query Store, tuning) · SSIS · SSAS Tabular and Multidimensional · SSRS · Power BI (DAX, Power Query, Report Server, Service, RLS) |
| **Modern data stack** | dbt · ClickHouse · Grafana · Metabase |
| **Agentic AI** | AI agents that build and review BI work safely: Claude Code, Codex, MCP servers and agent skills |
| **Everyday tools** | DAX Studio · Tabular Editor · Python · Git |

## Ready for AI coding agents

Every project ships an `AGENTS.md` and agent skills, so Claude Code, Codex, OpenCode, Gemini CLI, Cursor and Copilot can follow the same safe workflow you would: read-only checks first, synthetic test data, and no change to a live server or dashboard until a person approves it.

## Projects

### Power BI and Analysis Services

| Project | What it does |
|---|---|
| [Report-Server-Monitoring](https://github.com/MostafaTabiefar/Report-Server-Monitoring) | A ready-made dashboard and T-SQL queries for Power BI Report Server. See which reports people use, who has access to them and which scheduled refreshes failed |
| [Reporting-Service-SSRS-Monitoring](https://github.com/MostafaTabiefar/Reporting-Service-SSRS-Monitoring) | The same idea for SSRS. Find slow and unused reports, separate views from exports, check user access and catch failed subscriptions |
| [powerbi-tabular-performance-playbook](https://github.com/MostafaTabiefar/powerbi-tabular-performance-playbook) | Make Tabular models smaller and faster without changing a single number in the reports. On one production model it cut slow measures from 20 seconds to under 0.1 |
| [DAX-Best-Practices](https://github.com/MostafaTabiefar/DAX-Best-Practices) | 15 best practices and 10 tested patterns to copy into your model, with blanks, negative values and unfinished periods already handled |
| [Shamsi-Persian-Calendar-in-Power-Query](https://github.com/MostafaTabiefar/Shamsi-Persian-Calendar-in-Power-Query) | A complete Shamsi (Jalali) date table for Power BI and Excel: 38 columns from one Power Query script |

### SQL Server

| Project | What it does |
|---|---|
| [sql-server-query-store-tuning](https://github.com/MostafaTabiefar/sql-server-query-store-tuning) | A step-by-step method and tools to find slow queries, rewrite them and prove the output is still the same. One procedure went from 491 seconds to 0.4 |

### Grafana

| Project | What it does |
|---|---|
| [grafana-dashboard-workflow](https://github.com/MostafaTabiefar/grafana-dashboard-workflow) | Change a live dashboard without breaking it: test the edit, review a preview copy, then publish it |
| [grafana-performance-playbook](https://github.com/MostafaTabiefar/grafana-performance-playbook) | Find out why a dashboard or the Grafana server is slow: lint the dashboard offline, time every panel's queries, then apply the fixes only after they are approved |
| [grafana-echarts-design-kit](https://github.com/MostafaTabiefar/grafana-echarts-design-kit) | KPI cards, trends against target and ranked bars for polished Grafana dashboards. The demo runs without a database |

### Metabase

| Project | What it does |
|---|---|
| [metabase-dashboard-workflow](https://github.com/MostafaTabiefar/metabase-dashboard-workflow) | Build or change a dashboard from a short spec: every query is checked with several filter values, a preview is reviewed, and only then is it published |
| [metabase-design-kit](https://github.com/MostafaTabiefar/metabase-design-kit) | A design system for Metabase: colours checked for dark mode and colour blindness, one recipe per business question, a layout builder and a design lint |

### Open-source safety

| Project | What it does |
|---|---|
| [publish-safe-kit](https://github.com/MostafaTabiefar/publish-safe-kit) | Scans a project for passwords, internal addresses and private names before you make it public, and blocks the commit if it finds any |

## Contact

Have a question, an idea or a similar problem? Send me a message. For a bug, please open an issue in that project.

- Telegram: [@Mostafat99](https://t.me/Mostafat99)
- LinkedIn: [mostafa-tabiefar](https://www.linkedin.com/in/mostafa-tabiefar)
