# Harshil Agrawal

MS Data Science at Virginia Tech, Modeling and Algorithms track. I build ML systems end to end, from the model through the API, tests and deployment, and I report what the numbers do and don't prove.

**Looking for a Summer 2027 Data Science or ML internship, anywhere in the US.**

[Portfolio](https://harshil-portfolio.duckdns.org/) · [LinkedIn](https://www.linkedin.com/in/harshil-agrawal) · [harshilshailesh@vt.edu](mailto:harshilshailesh@vt.edu)

## Start here

| Project | What it is | Evidence |
|---|---|---|
| [Mortgage PII Service](https://github.com/Harshil411/mortgage-pii-service) | Finds and anonymizes PII in mortgage documents with local Hugging Face token-classification models behind a FastAPI and React app. Nothing leaves the machine. | 0.977 strict micro-F1, 0.981 precision and 0.974 recall on 2,070 labelled spans across 120 held-out synthetic documents. 267 tests, eval gate in CI. |
| [NexTriage](https://github.com/Harshil411/nextriage) | ER triage decision support that pairs a calibrated severity classifier with a bed, physician and time-slot optimizer. Built with Siddharth Pal and Vasu Patel. | 263 tests with an 85% coverage floor. Outcome and protected attributes are never model inputs. |
| [Autonomous Data Pipeline Builder](https://github.com/Harshil411/autonomous-data-pipeline-builder) | Turns a plain-English data request into a tested, versioned data pipeline. Built with Siddharth Pal and Vasu Patel. | Five agents (planner, stage coder, tester, debugger, validator) under a LangGraph state machine, with an 8-request benchmark suite. |
| [Portfolio + ML microservice](https://github.com/Harshil411/portfolio) | FastAPI site with a live Random Forest defect-prediction endpoint, Dockerized and deployed on GCP with CI/CD. | [Live demo](https://harshil-portfolio.duckdns.org/) |

## Research

**A Hybrid LSTM + Deep Reinforcement Learning Framework for Enterprise-Grade Decision Support and Automated Trading**, accepted at IEEE ICCICT 2026, forthcoming. I trained the LSTM forecaster in PyTorch and the PPO, DQN and SAC agents on NIFTY 50 data. Code is in [DeepRL-Trading-System](https://github.com/Harshil411/DeepRL-Trading-System), my fork of the project's shared repository.

## Industry work, employer-owned code

**Prowess Consulting.** Built an LLM-powered WhatsApp ordering assistant for pharmaceutical distribution, with Azure OpenAI intent classification over a 1,500+ product catalog, cart editing, out-of-stock substitutes and Snowflake conversation logging. Also built SalesVitals, a FastAPI data product for field reps that replaced recurring high-cost Snowflake queries with a validated SQLite snapshot workflow.

## Now

Building a causal study of NYC congestion pricing.

`Python` `SQL` `PyTorch` `scikit-learn` `Hugging Face` `FastAPI` `Docker` `GitHub Actions` `Snowflake` `Azure OpenAI` `GCP`
