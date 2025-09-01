# Albus: The Multi-Engine Data Optimizer 🧠

**Project Overview:** `Albus` is an intelligent, multi-engine optimizer for data lakehouse environments. It solves a major pain point for data teams who use multiple query engines (e.g., Trino and Spark) on the same Apache Iceberg data lake. By providing a unified, LLM-powered platform for query analysis and optimization, `Albus` eliminates performance bottlenecks and enforces governance across your entire data ecosystem.

`Albus` is not just a tool; it's a strategic platform that automates a data engineer's workflow. It moves beyond a simple diagnostic tool and provides a complete, end-to-end solution for managing a complex data stack.

### Key Features ✨

* **LLM-Powered Query Analysis:** Uses a Large Language Model (LLM) to analyze query plans from both Trino and Spark. `Albus` translates complex operator trees into human-readable explanations, providing a clear understanding of query execution.
* **Cross-Engine Optimization:** Identifies suboptimal queries and provides actionable tuning recommendations that are valid for both engines. This includes suggesting query hints, rewriting SQL for better performance, and identifying common anti-patterns.
* **Automated Data Governance:** Integrates with an open-source data quality tool like **Great Expectations** to enforce a single, consistent data governance policy across all data assets.
* **Data-Aware Validation:** The tool uses Trino and Spark to perform a real-time schema validation, ensuring that the LLM's output is not a hallucination and that the generated SQL is logically and syntactically correct.

### Architecture 🏗️

The architecture of `Albus` is a multi-layered, Python-based system designed for resilience and scalability.

1.  **The Python Service (`Albus-API`):** This is a FastAPI-based service that acts as the intelligent front end for your system. It receives a user's natural language prompt and orchestrates the entire optimization process.
2.  **The LLM Integration:** The `Albus-API` makes an asynchronous API call to an LLM, passing it a query plan and a set of predefined prompts. The LLM's role is to act as a strategic analysis layer.
3.  **The Data Engines:** `Albus` uses the `trino-python-client` and a PySpark client to run queries and retrieve `EXPLAIN` plans from both engines.
4.  **The Validation Layer:** A Pydantic-based validation layer checks the LLM's output for logical, semantic, and syntactical errors before any recommendations are presented to the user.

### High-Level Implementation Steps 🛠️

1.  **Orchestration:** Build a FastAPI service with two primary endpoints: `/optimize` and `/validate`.
2.  **Trino/Spark Integration:** Implement a data client that can connect to a running Trino and Spark cluster. The client should be able to run queries and retrieve `EXPLAIN` plans in `JSON` format.
3.  **LLM Integration:** Create a structured prompt that tells the LLM to act as a performance expert. The prompt should include the raw SQL query and the `JSON` plan from both engines.
4.  **Validation and Reporting:** Implement a Pydantic-based validation layer that checks the LLM's output for correctness. The service should then return a clean, human-readable report with the LLM's recommendations.

### Getting Started 🚀

To get started with `Albus`, clone this repository, install the necessary dependencies, and set up your environment variables for your LLM and data engines.

```bash
git clone [https://github.com/joshuaFordyce/Albus.git](https://github.com/joshuaFordyce/Albus.git)
cd Albus
pip install -r requirements.txt

```
Contributing

1. This is an open-source proect and contributions are highly welcome. if you have an idea for a new feature or a bug fix, please feel free to submit a pull request.
2. To get started, please see our contributing guide

License
1. This project is licensed under the Apache 2.0 License
