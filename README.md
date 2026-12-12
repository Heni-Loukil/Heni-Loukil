<h1 align="center">Hi, I'm Heni Loukil 👋</h1>
<h3 align="center">Machine Learning Engineer · LLM Agents, Retrieval & Evaluation</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/heni-loukil"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:heni.loukil.contact@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://openaccess.thecvf.com/content/WACV2026/papers/Olaoluwa_GeoHSAF_Geometric_Hippocampus_Shape_Analysis_Framework_for_Longitudinal_Alzheimers_Disease_WACV_2026_paper.pdf"><img src="https://img.shields.io/badge/Paper-GeoHSAF_·_WACV_2026-6E5FD6?style=flat" alt="GeoHSAF, WACV 2026"/></a>
</p>

I build **production LLM systems** that stay correct after the next change: **tool-calling agents**,
the **retrieval** underneath them, and the **evaluation** that decides what ships. I'm a Machine
Learning Engineer at **InstaDeep** (since January 2025), delivering agents and RAG systems for clients in regulated
industries. Before that, I researched **early Alzheimer's detection with geometric deep learning** at
the **ICUBE laboratory** in Strasbourg, work published at **WACV 2026**.

### 🔨 What I work on

- **Agents in production.** Tool-calling agents on Databricks and MLflow, with search fallbacks,
  input guardrails and context compression.
- **Evaluation first.** LLM-as-judge scoring with rubrics calibrated against expert grades, and a
  regression gate on every release.
- **The data underneath.** Medallion pipelines on Delta Lake and PySpark, with vision-language
  extraction for documents whose meaning lives in tables and figures.
- **Small models, reliable harnesses.** Local 8B models made dependable by checking their output in code.

### 📌 Selected work

| Project | What I did | Stack |
|---|---|---|
| **Electronic Lab Notebook Assistant**<br/><sub>2026 · in production</sub> | Architected the medallion platform from API ingestion to query-ready tables, built the multi-tool agent and its retrieved-context compression, and shipped it to three production surfaces; LLM-as-judge and human evaluation reached 4.15/5 correctness | <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks"/> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"/> <img src="https://img.shields.io/badge/Delta_Lake-003366?style=flat-square&logo=delta&logoColor=white" alt="Delta Lake"/> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/> |
| **Oncology Knowledge Assistant**<br/><sub>2025</sub> | Built multimodal ingestion (VLM extraction of PDF, PPTX and DOCX to Markdown), per-format chunking, a hybrid-retrieval agent and a PPTX report generator; LLM-as-judge regression tests raised correctness from 88% to 98% | <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks"/> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain"/> <img src="https://img.shields.io/badge/Vector_Search-5A4FCF?style=flat-square" alt="Vector Search"/> <img src="https://img.shields.io/badge/VLM-8A2BE2?style=flat-square" alt="VLM"/> |
| **[quire](https://github.com/Heni-Loukil/quire)**<br/><sub>2026 · personal</sub> | Wiki and knowledge graph from a folder of git repos, run on a local LLM, with checked citations | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"/> <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude"/> |
| **[GeoHSAF](https://openaccess.thecvf.com/content/WACV2026/papers/Olaoluwa_GeoHSAF_Geometric_Hippocampus_Shape_Analysis_Framework_for_Longitudinal_Alzheimers_Disease_WACV_2026_paper.pdf)**<br/><sub>WACV 2026 · research</sub> | Geometric deep learning for longitudinal Alzheimer's classification from hippocampal shape | <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/> <img src="https://img.shields.io/badge/Geometric_DL-555555?style=flat-square" alt="Geometric DL"/> |

### 🧰 Stack

**GenAI & agents**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Agno](https://img.shields.io/badge/Agno-000000?style=flat)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-000000?style=flat)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-000000?style=flat)

**Data & retrieval**<br/>
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366?style=flat&logo=delta&logoColor=white)
![Weaviate](https://img.shields.io/badge/Weaviate-00C29A?style=flat)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat&logo=qdrant&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)

**Engineering**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

**Machine learning**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Geometric DL](https://img.shields.io/badge/Geometric_deep_learning-555555?style=flat)

### 🎓 Background

Engineering diploma in Computer Science, Networks and Telecommunications from **INSAT**, Tunis,
2024, with research at the **ICUBE laboratory**, Strasbourg,
which led to *GeoHSAF* at WACV 2026. The older repositories below are student projects
(sentiment classification with BERT, hippocampus analysis for Alzheimer's).

### 🌍 Languages

Arabic (native) · French (professional) · English (professional)

---

<p align="center"><i>Open to conversations about ML and AI engineering roles. Reach me on <a href="https://www.linkedin.com/in/heni-loukil">LinkedIn</a>.</i></p>
