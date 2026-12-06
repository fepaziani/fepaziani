## Felipe Paziani

Economist building data and AI tools. Business Consultant at Peers Consulting + Technology in São Paulo, previously Data Analyst at Alvarez & Marsal.

Most of my work sits where a business question meets data nobody has cleaned yet.

[Portfolio](https://fepaziani.github.io) · [LinkedIn](https://www.linkedin.com/in/fepaziani/)

### What I've built

| Project | What it does | Result |
|---|---|---|
| Invoice extraction<br>Alvarez & Marsal<br>[open rebuild](https://github.com/fepaziani/invoice-photo-extraction) | Deep learning model that reads low-quality photos of Brazilian invoices, separates invoices from sales receipts and extracts value and description for the finance entries and the forecast | Reviewing 1,000 invoices: about a week → 10 minutes |
| Competitor mapping agent<br>Peers<br>[open rebuild](https://github.com/fepaziani/competitor-mapping-agent) | LLM agent that maps competitors in home services (handyman work, appliance repair, upholstery cleaning), a market with no public database. Every fact keeps its source | Market research: one quarter → one week |
| Finance reporting with a chatbot<br>Peers<br>[open rebuild](https://github.com/fepaziani/finance-reporting-chatbot) | ETL that unified an insurer's finance spreadsheets (R$100M+ budget) into a self-updating Looker Studio dashboard, with a chatbot that builds analyses on the cleaned data | Monthly report: about a month → one day |
| Case-study generator<br>Peers | Python pipeline that turns a project one-pager into website and deck case studies, plus a review hub where the practice and Marketing both sign off | Four real cases run end to end |

Client names, data and code stay private. The first three have open rebuilds, written from scratch on synthetic or fictional data, with tests and measured results. The write-ups are on the [portfolio](https://fepaziani.github.io).

### Public code

| Repo | What it does |
|---|---|
| [ML.Data](https://github.com/fepaziani/ML.Data) | spaCy NER model that pulls the description and the reference out of messy invoice lines (synthetic data) |
| [text.similarity](https://github.com/fepaziani/text.similarity) | Groups Portuguese documents by meaning with spaCy vectors and Ward clustering, choosing the number of groups by silhouette score |
| [CNPJ.API](https://github.com/fepaziani/CNPJ.API) | FastAPI service that fills a spreadsheet of Brazilian company IDs (CNPJ) with public registry data, within the source's rate limit |
| [legal.download](https://github.com/fepaziani/legal.download) | Bulk download of court documents: Selenium logs in once, then the session is reused for parallel downloads |

### Toolkit

Python (pandas, scikit-learn, spaCy, deep learning) · SQL (Databricks) · LLM agents and automation with Claude (API and Claude Code) · ETL · Looker Studio · Power BI · econometrics

### Now

Business Consultant at Peers Consulting + Technology. Open to data and applied AI roles, in Brazil or abroad.

Portuguese (native) · English (C2, EF SET 87/100) · Spanish (B1) · French (A2)
