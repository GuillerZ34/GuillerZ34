<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1000&color=00F700&center=true&vCenter=true&width=800&lines=AI+%26+Data+Science+Builder;Python+%7C+ML+%7C+LLMs+%7C+Data+Pipelines;Telecom+Engineering+Background;Always+Building+Something+Real+%F0%9F%9A%80" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=GuillerZ34&color=brightgreen" alt="profile views" />
  <img src="https://img.shields.io/badge/Focus-AI%20%26%20Data%20Science-brightgreen" />
  <img src="https://img.shields.io/badge/English-C1%20Certified-blue" />
  <img src="https://img.shields.io/badge/Location-Colombia-success" />
</p>

---

## Hi, I'm Guillermo Zuñiga 👋

I'm a final-year Telecom Engineering student at Universidad del Cauca transitioning into **AI and Data Science**. My focus for the past two years has been building real systems — not just completing coursework.

I work at the intersection of data engineering, machine learning, and LLM integration. My telecom background gives me hands-on experience with networked systems and real-world data — context that's rare in candidates coming purely from CS or math.

📫 **guillerzuniga@unicauca.edu.co** &nbsp;|&nbsp; 🔗 [LinkedIn](https://www.linkedin.com/in/guillermo-zuniga-segura) &nbsp;|&nbsp; 🌐 [Portfolio](https://guillermo-zuniga.netlify.app)

---

## 🛠️ Featured Projects

### 🧭 Request Triage — Fine-Tuned Small Language Model
> End-to-end system that turns customer messages into structured JSON, with a live demo

- Generated and validated ~1,000 synthetic examples with a teacher LLM and reviewed a 100-message test set by hand
- Fine-tuned **Qwen2.5-0.5B** with **LoRA** (4 min on a free GPU) and compared it with a 550B LLM baseline: **81% vs 78% exact match**, 100% valid JSON (differences within noise at n=100; limitations documented)
- Served on CPU with **FastAPI**; rule layer for deterministic checks and a **LangGraph** human-approval workflow
- **Docker** build and 33 automated tests run in **GitHub Actions** CI

**Stack:** `Python` `PyTorch` `PEFT / LoRA` `FastAPI` `LangGraph` `Pydantic` `Docker` `GitHub Actions`

🔗 [View Repository](https://github.com/GuillerZ34/slm-request-triage) &nbsp;|&nbsp; 🚀 [Live Demo](https://huggingface.co/spaces/guillez34/request-triage-slm)

---

### 🔀 PRISM — PPO Routing with Intelligent SLM-driven Reward Modulation for SDN
> Undergraduate thesis work combining Deep Reinforcement Learning with fine-tuned Small Language Models for adaptive network routing — *in progress*

- Co-developing a hybrid architecture: a custom-built **PPO** reinforcement learning agent paired with a fine-tuned **Small Language Model (SLM)** inside an SDN Knowledge Plane
- Evaluated 3 SLM variants (**SmolLM2-1.7B**, **Gemma2-2B**, **Qwen2.5-0.5B**) fine-tuned with **LoRA** and **DoRA**, benchmarking their ability to predict context-aware reward-shaping weights
- Currently integrating the SLM's predicted weights into the PPO agent's reward function, targeting measurable gains in latency, throughput, and packet loss
- Repository to be published once the PPO + SLM integration is complete and validated

**Stack:** `Python` `PyTorch` `PPO / Reinforcement Learning` `LoRA / DoRA Fine-Tuning` `SDN` `LLMs`

---

### 🌱 SMAI — Intelligent Agricultural Monitoring System
> IoT + AI system for real-time crop monitoring and automated irrigation decisions

- **ESP32** collects soil moisture and temperature sensor data
- **Firebase Realtime Database** stores and syncs data in real time
- **LLM via OpenRouter API** generates intelligent irrigation recommendations (Generative AI)
- **Streamlit + Plotly** dashboard with live updates and push notifications via ntfy.sh
- Full pipeline from raw sensor signal to automated decision — no manual intervention

**Stack:** `Python` `Firebase` `LLM / OpenRouter` `Streamlit` `Plotly` `Pandas` `IoT` `ESP32`

🔗 [View Repository](https://github.com/GuillerZ34/SMAI-Project)

---

### 🎬 MovieLens Data Pipeline & D3.js Visualization
> End-to-end data engineering pipeline on the MovieLens ratings dataset

- Ingests and cleans raw MovieLens data using **Pandas** and **NumPy**
- Transforms and loads into a structured **SQLite** database via a custom ETL pipeline
- Renders interactive **D3.js** visualizations of rating distributions and top-rated content
- Demonstrates the full data lifecycle: ingest → wrangle → store → visualize

**Stack:** `Python` `Pandas` `NumPy` `SQLite` `SQL` `ETL` `D3.js` `Data Visualization`

🔗 [View Repository](https://github.com/GuillerZ34/Movies-Project)

---

## 🧰 Tech Stack

<p align="left">
  <code><img height="45" src="https://www.vectorlogo.zone/logos/python/python-ar21.svg" alt="Python"></code>
  <code><img height="45" src="https://raw.githubusercontent.com/pandas-dev/pandas/main/web/pandas/static/img/pandas.svg" alt="Pandas"></code>
  <code><img height="45" src="https://www.vectorlogo.zone/logos/numpy/numpy-ar21.svg" alt="NumPy"></code>
  <code><img height="45" src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" alt="Scikit-learn"></code>
  <code><img height="45" src="https://www.vectorlogo.zone/logos/jupyter/jupyter-ar21.svg" alt="Jupyter"></code>
  <code><img height="45" src="https://www.vectorlogo.zone/logos/sqlite/sqlite-ar21.svg" alt="SQLite"></code>
  <code><img height="45" src="https://www.vectorlogo.zone/logos/firebase/firebase-ar21.svg" alt="Firebase"></code>
</p>

**Also working with:** FastAPI · LangGraph · Docker · Hugging Face · Streamlit · Plotly · D3.js · SQLite · OpenRouter API · ntfy.sh · GitHub

---

## 📜 Certifications

**In Progress**

| Certification | Issuer | Progress |
|---|---|---|
| IBM Data Science Professional Certificate | IBM | 6/12 courses — since Jun. 2026 |
| Mathematics for Machine Learning Specialization | Imperial College London | 1/3 courses — since Sep. 2026 |
| GCI World 2026 | University of Tokyo (Matsuo-Iwasawa Lab) | Ongoing — since Sep. 2026 |

**Completed**

| Certification | Issuer | Date |
|---|---|---|
| Pandas, Data Cleaning | Kaggle | Aug. 2026 |
| Data Visualization, Intro to SQL | Kaggle | Sep. 2026 |
| Python for Everybody Specialization (5 courses) | University of Michigan | Feb. 2026 |
| EF SET English Certificate — C1 Advanced (62/100) | EF SET | — |

[→ View all certifications on LinkedIn](https://www.linkedin.com/in/guillermo-zuniga-segura)

---

## 📊 GitHub Activity

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=GuillerZ34&theme=chartreuse-dark&hide_border=true" alt="GitHub Streak" />
</p>

---

## 🤝 Let's connect

I'm actively looking for **entry-level roles in data science, machine learning, or AI engineering** where I can contribute from day one.

<p align="left">
  <a href="https://www.linkedin.com/in/guillermo-zuniga-segura" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/174/174857.png" height="28" width="36" alt="LinkedIn"></a>
  <a href="mailto:guillerzuniga@unicauca.edu.co"><img src="https://upload.wikimedia.org/wikipedia/commons/7/7e/Gmail_icon_%282020%29.svg" height="28" width="36" alt="Email"></a>
</p>
