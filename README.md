<p align="center">
  <img src="./banner.jpg" alt="Curiosity, Quantified. MS Data Science, Virginia Tech. Machine Learning, LLM Systems, Data Pipelines." width="100%">
</p>

<h1 align="center">Harshil Agrawal</h1>

<p align="center">
  I build ML systems end to end, from the model through the API, tests and deployment,<br>
  and I report what the numbers do and don't prove.
</p>

<p align="center"><b>Looking for a Summer 2027 Data Science or ML internship, anywhere in the US.</b></p>

<p align="center">
  <a href="https://harshilagrawal.com/"><img src="https://img.shields.io/badge/Portfolio-0b5cad?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/harshil-agrawal"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:harshilshailesh@vt.edu"><img src="https://img.shields.io/badge/Email-861f41?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

## Featured work

| Project | What it is | Evidence |
|---|---|---|
| [NYC Congestion Pricing Study](https://github.com/Harshil411/nyc-congestion-pricing) | Difference-in-differences study of whether NYC's congestion toll changed for-hire trip speeds inside the zone, on 544.5M TLC trips in DuckDB. The analysis plan was committed before any result was computed. | **+1.4%** estimated speed effect, 95% interval -0.8% to +3.6%, so it can't be told apart from zero. 19 placebo dates showed standard clustered errors understated the uncertainty 5.7-fold. 134 tests. |
| [Mortgage PII Service](https://github.com/Harshil411/mortgage-pii-service) | Finds and redacts 19 types of PII in mortgage documents. When matches overlap, checksum validators and rules outrank spaCy NER (via Presidio), and the FastAPI service runs with networking disabled, so nothing leaves the machine. | **0.977** strict micro-F1, 0.981 precision and 0.974 recall on 2,070 labelled spans across 120 held-out synthetic documents. 267 tests, eval gate in CI. |
| [NexTriage](https://github.com/Harshil411/nextriage) | ER triage decision support that pairs a calibrated severity classifier with a bed, physician and time-slot optimizer. Built with Siddharth Pal and Vasu Patel. | **263** tests with an 85% coverage floor. Outcome and protected attributes are never model inputs. |
| [Autonomous Data Pipeline Builder](https://github.com/Harshil411/autonomous-data-pipeline-builder) | Turns a plain-English data request into a tested, versioned data pipeline. Built with Siddharth Pal and Vasu Patel. | **5** agents (planner, stage coder, tester, debugger, validator) under a LangGraph state machine, with an 8-request benchmark suite. |
| [Grants Team Builder](https://github.com/Harshil411/grants-team-builder) | Streamlit app that harvests about 1,470 open grants.gov solicitations and proposes a Virginia Tech College of Science faculty team for any one of them. Code picks the team; the LLM only turns the solicitation into search areas and explains the result. | **0.83** department precision on 13 real solicitations, against 0.69 for a no-LLM baseline. 8 of 8 planted errors caught by a code verifier. 164 tests. |
| [Portfolio + ML microservice](https://github.com/Harshil411/portfolio) | FastAPI site with a live Random Forest defect-prediction endpoint, Dockerized and deployed on GCP with CI/CD. | [Live demo](https://harshilagrawal.com/demo) |

## Tech stack

| | |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-0b5a7a?style=flat-square) ![Java](https://img.shields.io/badge/Java-b0471b?style=flat-square&logo=openjdk&logoColor=white) ![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **ML and AI** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-0067b8?style=flat-square) |
| **Data** | ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white) ![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black) ![Hive](https://img.shields.io/badge/Hive-FDEE21?style=flat-square&logo=apachehive&logoColor=black) |
| **Serving and infra** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0067b8?style=flat-square) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |

## Research

**A Hybrid LSTM + Deep Reinforcement Learning Framework for Enterprise-Grade Decision Support and Automated Trading**, accepted at IEEE ICCICT 2026, forthcoming. I trained the LSTM forecaster in PyTorch and the PPO, DQN and SAC agents on NIFTY 50 data. Code is in [DeepRL-Trading-System](https://github.com/Harshil411/DeepRL-Trading-System), hosted on a teammate's account and forked here.

## Industry work, employer-owned code

**Prowess Consulting.** Built an LLM-powered WhatsApp ordering assistant for pharmaceutical distribution, with Azure OpenAI intent classification over a 1,500+ product catalog, cart editing, out-of-stock substitutes and Snowflake conversation logging. Also built SalesVitals, a FastAPI data product for field reps that replaced recurring high-cost Snowflake queries with a validated SQLite snapshot workflow.
