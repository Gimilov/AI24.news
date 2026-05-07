# AI24.news
![Logo](./assets/logo.png)

AI-powered news aggregation platform focused on AI-related developments, capable of ingesting articles from multiple sources, clustering related stories, analyzing sentiment, and generating aggregated summaries.

> Source code cannot be shared because the project originated from coursework under Georgia Tech CS6211 and follows the Georgia Tech Honor Code: [https://policylibrary.gatech.edu/student-life/student-code-conduct](https://policylibrary.gatech.edu/student-life/student-code-conduct)

> **Project status:** The platform is currently offline because it was hosted using Azure for Students credits, which have since expired.

---

# Demo

## Homepage

![Homepage Screenshot](./assets/main-page.jpeg)

---

## Story Aggregation View

![Story Aggregation Screenshot](./assets/story-details.jpeg)

---


# Architecture
The platform used an event-driven Azure architecture.

## High-Level Architecture
![High-Level Architecture Diagram](./assets/high-level-architecture.png)
> *Dashed = not implemented yet*


## Ingestion + AI Pipeline
![Ingestion and AI Pipeline](./assets/ai-ingestion-pipeline.png)

* Azure Functions ingested news articles
* Kafka/Event Hub handled asynchronous processing
* NLP workers performed sentiment analysis and embedding generation
* A clustering service grouped related stories
* PostgreSQL stored aggregated results exposed through backend APIs
* Frontend traffic was routed through Azure Front Door and API Gateway
---

# Stack

* Next.js / React
* Azure Functions
* Kafka Event Hub
* PostgreSQL
* Azure Front Door
* NLP + embedding workers
* Semantic clustering pipeline
