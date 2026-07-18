<h1 align="center">Hi, I'm Prasanth Kumar 👋</h1>

<p align="center">
  <b>BI / Data Engineer & Full-Stack Developer</b> · turning raw data into decisions and shipping the tools around it
</p>

<p align="center">
  📍 India · open to remote &nbsp;·&nbsp; 🎓 B.Tech CS, IIT Palakkad &nbsp;·&nbsp; 💼 BI & Full-Stack Developer
</p>

<p align="center">
  <a href="https://prasanthkumar-portfolio.netlify.app/"><img src="https://img.shields.io/badge/🏁_Live_Portfolio-The_Career_Race-39d0d8?style=for-the-badge&logoColor=white" alt="Live Portfolio"/></a>
  <a href="mailto:chilakaprasanthkumar6@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/prasanth-kumar-945584284"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

<p align="center"><i>🏎️ My portfolio is an interactive 3D racing game — <a href="https://prasanthkumar-portfolio.netlify.app/">race my career at prasanthkumar-portfolio.netlify.app</a></i></p>

---

### 🧭 About me

I build the full path from **messy data → trusted numbers → a story a leader can act on**, and I'm just as comfortable writing the T-SQL underneath as the React on top.

- 🔭 ~3 years across **BI & full-stack** (currently AMPCO Manufacturers; previously William O'Neil India): Power BI dashboards with advanced DAX, SSIS/SSDT ETL pipelines into a SQL Server warehouse, dimensional (star-schema) data modeling, and React/Node apps on top.
- 🧪 By night I go deeper into the craft — **statistically correct experimentation**, **grounded LLM systems**, and **automation** that removes my own busywork.
- 🎯 Guiding principle in my recent work: **let deterministic code compute every number, and let the LLM only narrate it** — so an AI feature never invents a figure.
- 🌱 Currently sharpening: causal inference, data engineering at scale, and production LLM apps.

---

### 🛠️ Tech stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL%20%2F%20T--SQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Data & BI**
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![SSIS](https://img.shields.io/badge/SSIS%20%2F%20ETL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Backend & Web**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**Cloud & Tooling**
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### 🚀 Featured projects

| Project | What it does | Stack |
| --- | --- | --- |
| **[AI BI Insights Generator](https://github.com/klausmaster168/ai-bi-insights)** | Upload a spreadsheet → get a decision-ready executive brief in ~30s. A pandas/scipy engine computes **every** number; the LLM only narrates, and a verifier rejects any figure it can't trace back to the data. | FastAPI · pandas/scipy · Plotly · Streamlit · Docker · CI |
| **[text-to-sql-assistant](https://github.com/klausmaster168/text-to-sql-assistant)** | Ask a database questions in English → get the SQL *and* the answer, behind a deterministic **guardrail layer** (SELECT-only, schema-validated, bounded) so even an LLM can't run anything unsafe. Runs with no API key. | sqlglot · DuckDB · LLM (optional) |
| **[retail-elt-pipeline](https://github.com/klausmaster168/retail-elt-pipeline)** | An end-to-end **ELT pipeline** on DuckDB: raw extracts → a tested **star schema** via an idempotent merge, gated by 8 automated **data-quality checks** that fail the build if the numbers can't be trusted. | DuckDB · SQL · Python · CI |
| **[ml-model-monitor](https://github.com/klausmaster168/ml-model-monitor)** | Model **drift & monitoring**: data drift (PSI, KS, chi-square) plus performance & **calibration** decay (AUC, Brier, ECE), rolled up to OK/WARN/ALERT with an HTML report. | NumPy · SciPy · scikit-learn |
| **[material-shortage-powerbi](https://github.com/klausmaster168/material-shortage-powerbi)** | A Power BI report that answers "what are we about to run short on, and what do we do?" — a star-schema model over demand, inventory & open work orders, ending in a prioritized **Critical Items Action List**. | Power BI · DAX · dimensional modeling |
| **[churn-explainability](https://github.com/klausmaster168/churn-explainability)** | A churn classifier that doesn't stop at a prediction: **SHAP** explanations validated against known drivers, a calibration check, an **expected-value** retention decision, and a proper model card. | scikit-learn · SHAP · Python |
| **[demand-forecasting](https://github.com/klausmaster168/demand-forecasting)** | Material-shortage forecasting done honestly — baseline vs Holt-Winters vs recursive XGBoost on **leakage-safe rolling-origin backtests**, ranked by MASE. | XGBoost · statsmodels · pandas · CI |
| **[data-product-api](https://github.com/klausmaster168/data-product-api)** | A production-shaped **FastAPI** data service: API-key auth, per-key rate limiting, typed OpenAPI contracts, Docker + CI. The engineering that turns a notebook into a dependable service. | FastAPI · Pydantic · Docker · CI |
| **[edi-850-parser](https://github.com/klausmaster168/edi-850-parser)** | A full-stack tool that parses raw **EDI 850 (X12 purchase orders)** — the format manufacturers actually trade in — into validated orders, auto-flagging missing dates, zero-qty lines, and control-total mismatches. | Express · React/Vite · X12 EDI |
| **[work-order-tracker](https://github.com/klausmaster168/work-order-tracker)** | A shop-floor work-order app: Express + Postgres backend and a React dashboard with KPI cards and production-status updates. | Express · PostgreSQL · React/Vite |
| **[experiment-lab](https://github.com/klausmaster168/experiment-lab)** | A rigorous A/B testing & causal-inference toolkit — design a test, size it, analyze it correctly, and expose the classic ways teams fool themselves (peeking, Simpson's paradox). Calibrated test suite (FPR ≈ 5%, CI coverage ≈ 95%). | Python · NumPy/SciPy · statistics |
| **[job-search-automation](https://github.com/klausmaster168/job-search-automation)** | A local "command center" that fetches roles from multiple job boards, scores each against a real skill vocabulary, and auto-generates ATS-tailored resumes — all driven from a self-contained HTML dashboard. | Python (stdlib) · python-docx · HTML/JS |

> 💡 **AI BI Insights** is the one I'd read first — it's the clearest example of how I think about shipping AI responsibly: the model narrates, it never does the math. Together the projects trace the full arc — **predict → explain → decide → prove it with a real experiment** — and ground it in real BI/manufacturing work (Power BI, EDI, work orders).

---

### 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=klausmaster168&show_icons=true&hide_border=true&count_private=true&theme=default" alt="stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=klausmaster168&layout=compact&hide_border=true&theme=default" alt="top langs" />
</p>

---

### 📫 Let's talk

I'm open to **BI Engineer · Data Analyst · Data Engineer · Full-Stack / Software Engineer** roles.

- 📧 **chilakaprasanthkumar6@gmail.com**
- 💼 **[linkedin.com/in/prasanth-kumar-945584284](https://www.linkedin.com/in/prasanth-kumar-945584284)**

<sub>Thanks for stopping by — feel free to browse the pinned repos above. ⭐️</sub>
