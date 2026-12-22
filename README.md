<p align="center">
  <img src="./assets/banner.svg" alt="Hamza Ben Allou, full stack and data professional from Safi, Morocco" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/hamza-ben-allou-48ab31236"><img src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://huggingface.co/hamzabenX"><img src="https://img.shields.io/badge/Hugging_Face-hamzabenX-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
  <a href="https://www.kaggle.com/hamzabenallou"><img src="https://img.shields.io/badge/Kaggle-hamzabenallou-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"></a>
</p>

This profile is organised like the pipelines I build: **Bronze** is the raw facts, **Silver** is the tooling, **Gold** is what I shipped.

## 🥉 Bronze: raw facts

```sql
SELECT * FROM engineers WHERE name = 'Hamza Ben Allou';
```

| column | value |
|---|---|
| `location` | Safi, Morocco |
| `degree` | Master’s in Data Science and Analytics, FP Safi, Cadi Ayyad University (2026) |
| `roles` | Data Scientist · Data Analyst · Data Engineer · BI Analyst · AI/ML Engineer |
| `open_to` | Full-time roles and remote freelance analytics |

## 🥈 Silver: the toolbox

**Code and APIs**

<img src="https://skillicons.dev/icons?i=py,fastapi,mysql,postgres,mongodb,php,js,react,vite,latex" alt="Python, FastAPI, MySQL, PostgreSQL, MongoDB, PHP, JavaScript, React, Vite, LaTeX">

**Data engineering and BI**

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![dbt](https://img.shields.io/badge/dbt_Core-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-DAX_·_Power_Query-F2C811?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square)

**AI, ML and GenAI**

<img src="https://skillicons.dev/icons?i=pytorch,sklearn" alt="PyTorch, scikit-learn">

`XGBoost` `Transformers` `PEFT / LoRA` `Diffusers` `LangChain` `LangGraph` `FAISS RAG` `Gemini API` `StyleGAN2-ADA` `Stable Diffusion` `WavLM`

**Infrastructure**

<img src="https://skillicons.dev/icons?i=docker,git,ubuntu,vscode,vercel" alt="Docker, Git, Ubuntu, VS Code, Vercel">

## 🥇 Gold: shipped work

### 🎓 Flagship: EduBot, an Intelligent Tutoring System
A multi-agent Moodle plugin that adapts to each learner’s Felder-Silverman profile.

```mermaid
flowchart LR
    S([Student in Moodle]) --> O{Agent orchestrator}
    O --> P[Learner model<br/>Felder-Silverman]
    O --> R[RAG over course content]
    P --> G[Gemini API]
    R --> G
    G --> S
```

[Explore the repository →](https://github.com/hamzaX12/edubot-learning-assistant-multi-agent-rag)

### More from the Gold layer

| Domain | What I built |
|---|---|
| **Data engineering** | NYC Taxi Medallion pipeline in PySpark (2.86M+ records) |
| **ELT and BI** | Olist e-commerce: Snowflake → dbt Core → Power BI |
| **Dashboards** | [Adventure Works](https://github.com/hamzaX12/PowerBi_adventure_works_cycle_dashboard) · [Retail Analytics](https://github.com/hamzaX12/Retail-Analytics) · [Customer Shopping Behavior](https://github.com/hamzaX12/customer-shopping-behavior-analytics) |
| **Machine learning** | [Telco churn prediction](https://github.com/hamzaX12/Telco-Customer-Churn-Prediction) · [Bike purchase prediction](https://github.com/hamzaX12/bike-purchase-prediction) |
| **NLP** | NLLB-200 + LoRA for English–Moroccan Darija translation (DODa); DistilBERT and RoBERTa fine-tuning |
| **Speech** | PoMe-CoT, a WavLM + TinyLlama ASR prototype |
| **Generative vision** | Hybrid StyleGAN2-ADA + Stable Diffusion v1.5 pipeline |
| **Media compression** | JPEG AI vs VVC Intra vs JPEG 2000 on chest X-rays: rate-distortion and JPEG Trust provenance |
| **Distributed systems** | Bookie, an 8-service hotel app (FastAPI, MongoDB, Docker); federated learning with SPADE |

## 📊 Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=hamzaX12&theme=tokyonight&hide_border=true" alt="GitHub contribution streak">
</p>

---

<p align="center"><b>Have messy data or an idea for an AI product? Let’s move it to Gold.</b></p>
