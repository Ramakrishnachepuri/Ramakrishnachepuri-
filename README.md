# Ramakrishna Chepuri

**Data Engineering | Analytics | Artificial Intelligence**

I build data platforms, analytics solutions and AI-powered applications that help businesses solve real-world problems. My experience spans insurance, healthcare, life sciences and enterprise data systems.

I hold a Master's degree in Business Analytics from the University of Texas at Dallas and a background in Biotechnology.

[![Portfolio](https://img.shields.io/badge/Portfolio-ramakrishnachepuri.github.io-873B46?style=flat-square&labelColor=873B46&color=873B46)](https://ramakrishnachepuri.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ramakrishna--chepuri-873B46?style=flat-square&labelColor=873B46&color=873B46)](https://www.linkedin.com/in/ramakrishna-chepuri/)

[Portfolio](https://ramakrishnachepuri.github.io/) · [LinkedIn](https://www.linkedin.com/in/ramakrishna-chepuri/) · Based in Dallas, Texas

## Areas of expertise

<table>
  <tr>
    <td valign="top" width="50%">
      <h3>Data Engineering</h3>
      Databricks, Snowflake, PySpark, SQL, Python, dbt, ETL, Delta Lake and Apache Spark
    </td>
    <td valign="top" width="50%">
      <h3>Data Analytics &amp; Business Intelligence</h3>
      Tableau, Power BI, Data Modeling, Business Analytics and Data Visualization
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3>Artificial Intelligence</h3>
      LLMs, Agentic AI, RAG, Text-to-SQL, Machine Learning and AI Automation
    </td>
    <td valign="top" width="50%">
      <h3>Cloud &amp; Data Platforms</h3>
      Azure, AWS, GitHub, CI/CD and Workflow Orchestration
    </td>
  </tr>
</table>

## Featured projects

These are independent portfolio projects built on synthetic or public data. They are not employer or client work.

### 1. Enterprise Data Intelligence Agent (Agentic AI and Text-to-SQL)

**Business problem:** Business users wait on analysts for simple questions about sales, customers or claims, and answers from AI tools are hard to trust.

**Solution:** A multi-agent assistant where a business user asks a question in plain English. It writes and checks the SQL, runs it on a read-only connection, reads documents with citations, and checks every number in its answer against the real query result before showing it.

**Technologies:** LangGraph, Python, FastAPI, React, TypeScript, DuckDB, PostgreSQL, ChromaDB, Plotly, Ollama

**Key features:**
- Seven agents (supervisor, SQL, RAG, analyst, data quality, visualization, validation) working in one LangGraph flow
- SQL guardrails that block destructive queries, plus retries when a query fails
- Human approval before touching personal data such as customer emails
- Runs fully on a laptop with no paid API key

[Repository](https://github.com/Ramakrishnachepuri/enterprise-agentic-ai-assistant) · [Live demo](https://ramakrishnachepuri.github.io/playground/) · [Case study](https://ramakrishnachepuri.github.io/work/enterprise-data-intelligence-agent/)

A smaller, focused version of the Text-to-SQL idea, with an evaluation harness, is in [llm-text-to-sql-agent](https://github.com/Ramakrishnachepuri/llm-text-to-sql-agent).

### 2. RAG Document QA

**Business problem:** Teams spend time searching long PDFs and policy documents, and a chatbot that makes things up is worse than no chatbot.

**Solution:** A Retrieval-Augmented Generation service that answers questions from your own PDF and Markdown files and cites the exact source passage for every answer.

**Technologies:** Python, FastAPI, Streamlit, FAISS, Chroma, sentence-transformers, BM25, Docker

**Key features:**
- Hybrid search (keyword plus vector) merged with Reciprocal Rank Fusion, with optional reranking
- Answers with numbered citations, and an offline mode that quotes sources word for word
- Built-in evaluation with hit-rate and MRR on a labelled question set

[Repository](https://github.com/Ramakrishnachepuri/rag-document-qa) · [Case study](https://ramakrishnachepuri.github.io/work/rag-document-qa/)

### 3. ChurnGuard AI

**Business problem:** Subscription businesses lose revenue quietly, and customer success teams cannot review thousands of accounts to find the ones about to cancel.

**Solution:** A churn prediction product that scores each active customer's risk of cancelling in the next 30 days, explains why, converts it into revenue at risk, and drafts a retention plan and outreach email.

**Technologies:** Python, LightGBM, scikit-learn, FastAPI, Streamlit, Docker

**Key features:**
- Ranked call list by expected revenue at risk, with the main risk drivers for each customer
- On the synthetic test set: ROC-AUC 0.721, and the top 10% of customers by revenue at risk covered 49% of the revenue that actually churned
- AI retention copilot that suggests the play, the owner and a draft email

[Repository](https://github.com/Ramakrishnachepuri/churnguard-ai) · [Case study](https://ramakrishnachepuri.github.io/work/churnguard-ai/)

### 4. MedBridge AI (Healthcare AI)

**Business problem:** Lab reports and medicine information are hard for ordinary people to understand, especially in their own language.

**Solution:** A healthcare education app that explains lab reports, medicines and health questions in simple language in English, Telugu and Hindi, with every answer grounded in public health sources such as MedlinePlus. It is for education only and does not diagnose, prescribe or give doses.

**Technologies:** LangGraph, Python, FastAPI, React, TypeScript, Chroma, Tesseract OCR, pdfplumber

**Key features:**
- Reads a lab report PDF or image and flags values only against the range printed on that report
- Every sentence must cite a source, and uncovered questions get "I could not find this" instead of a guess
- Medicine information from RxNorm, openFDA and DailyMed with source links
- Uses synthetic reports only

[Repository](https://github.com/Ramakrishnachepuri/medbridge-ai) · [Case study with in-browser demo](https://ramakrishnachepuri.github.io/work/medbridge-ai/)

### 5. Real-time E-commerce Streaming Pipeline

**Business problem:** Online stores need to see revenue, top products and abandoned carts as they happen, not in tomorrow's report.

**Solution:** An end-to-end streaming pipeline that sends simulated clickstream and order events through Kafka into Spark Structured Streaming, then keeps live metrics in PostgreSQL and a parquet data lake.

**Technologies:** Apache Kafka, PySpark Structured Streaming, PostgreSQL, Python, Docker

**Key features:**
- Revenue per minute, top products and cart abandonment metrics updated in real time
- Bad records are quarantined, duplicates removed and late data handled with watermarks
- Unit tests plus an end-to-end streaming test, all runnable on a laptop

[Repository](https://github.com/Ramakrishnachepuri/realtime-ecommerce-streaming-pipeline) · [Case study](https://ramakrishnachepuri.github.io/work/realtime-ecommerce-streaming-pipeline/)

### 6. Modern Data Stack: Airflow and dbt

**Business problem:** Batch pipelines often break on reruns, change data silently and give no record of which rows were dropped.

**Solution:** A batch ELT pipeline on public NYC taxi trip data. Each month is extracted, loaded into DuckDB, modelled with dbt into a star schema, tested, and summarised in a data quality report, with Airflow running one month per run.

**Technologies:** Apache Airflow, dbt, DuckDB, Python, SQL, GitHub Actions

**Key features:**
- Safe reruns and backfills: each month is replaced as a whole partition
- 64 dbt tests and a data quality report that accounts for every rejected row and the reason
- Handles about 3 million real trip records per month in local runs

[Repository](https://github.com/Ramakrishnachepuri/modern-data-stack-airflow-dbt) · [Case study](https://ramakrishnachepuri.github.io/work/modern-data-stack-airflow-dbt/)

## More work

- [sales-incentive-compensation-analytics](https://github.com/Ramakrishnachepuri/sales-incentive-compensation-analytics): sales incentive compensation and commercial performance analytics on fictional data
- [SQL-Data-Warehouse-Project](https://github.com/Ramakrishnachepuri/SQL-Data-Warehouse-Project) and [sql-data-analytics-project](https://github.com/Ramakrishnachepuri/sql-data-analytics-project): a SQL Server medallion warehouse and the analytics built on it
- [Tableau_Projects](https://github.com/Ramakrishnachepuri/Tableau_Projects): interactive Tableau dashboards on Tableau Public

## Let's connect

I am open to conversations about Data Engineering, Analytics and AI opportunities. Please reach out on [LinkedIn](https://www.linkedin.com/in/ramakrishna-chepuri/) or see more of my work on my [portfolio](https://ramakrishnachepuri.github.io/).
