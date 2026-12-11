<!-- ===================== HEADER ===================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=Ayush%20Gupta&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Generative%20AI%20%26%20Machine%20Learning%20Engineer&descSize=20&descAlignY=60" width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=900&color=00D4FF&center=true&vCenter=true&width=760&lines=Building+RAG+systems+with+long-term+memory;LLMOps+%E2%80%A2+Langfuse+%E2%80%A2+RAGAS+%E2%80%A2+Evaluation;%F0%9F%A5%88+Smart+India+Hackathon+2025+National+Runner-Up;Open+to+Generative+AI+%2F+ML+Engineering+internships" alt="Typing SVG" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ayush--gupta018-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayush-gupta018/)
[![Email](https://img.shields.io/badge/Email-ag7654641@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ag7654641@gmail.com)
[![Followers](https://img.shields.io/github/followers/Ayushvir018?style=for-the-badge&logo=github&label=Followers)](https://github.com/Ayushvir018?tab=followers)
![Profile Views](https://komarev.com/ghpvc/?username=Ayushvir018&label=Profile+Views&color=0e75b6&style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Open_to_Internships-2ecc71?style=flat-square)
![CGPA](https://img.shields.io/badge/CGPA-8.10-blue?style=flat-square)
![AWS](https://img.shields.io/badge/AWS-Cloud_Practitioner-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![SIH](https://img.shields.io/badge/SIH_2025-National_Runner--Up-gold?style=flat-square)

</div>

---

## 👨‍💻 About Me

```python
class Ayush:
    name        = "Ayush Gupta"
    role        = "Generative AI & Machine Learning Engineer"
    education   = "B.Tech CSE @ KIET Group of Institutions (2024-2028) | CGPA 8.10"
    location    = "Ghaziabad, Uttar Pradesh, India 🇮🇳"
    builds      = ["RAG pipelines", "LLM-powered explainability", "ML classifiers", "IoT + AI systems"]
    practices   = ["Prompt Engineering", "RAGAS evaluation", "Langfuse observability", "LLMOps / MLOps"]
    seeking     = "Generative AI / ML Engineering internship"

    def philosophy(self):
        return "Build it, evaluate it, observe it, then make it actually help people."
```

I build and evaluate **end-to-end LLM systems**: Retrieval-Augmented Generation (RAG) pipelines, prompt engineering, **RAGAS** evaluation and **Langfuse** observability, backed by LLMOps/MLOps practices. My work ranges from a **conversational AI with long-term memory** to a **Gemini-powered Android malware detection platform** and **IoT safety systems** that go from sensors to ML to action.

---

## 🏆 Achievements

| 🏅 | Achievement | Details |
|:---:|---|---|
| 🥈 | **Smart India Hackathon 2025: National Runner-Up** | 2nd rank nationwide, AICTE |
| 🎯 | **India Innovates 2026: Top 12 National Finalist** | Pragati Maidan, New Delhi |
| 🎯 | **AI Arena Hackathon 2026: National-Level Finalist** | KIET, India |
| 🎯 | **Galgotia International Hackathon 2025: Finalist** | |
| ☁️ | **AWS Certified Cloud Practitioner** | Amazon Web Services, 2026 |

---

## 🚀 Featured Projects

### 🧠 Personal Mesh: RAG-Based AI Cognitive Companion
> A full-stack conversational AI with **long-term memory** that gives personalized, context-aware responses.

```mermaid
flowchart LR
    U["👤 User"] --> S["🖥️ Streamlit UI"]
    S --> E["🔢 Sentence Transformers<br/>Embeddings"]
    E --> V[("🗄️ ChromaDB<br/>Semantic Memory")]
    V --> P["✍️ Prompt Engineering<br/>Grounded Context"]
    P --> L["🤖 LLM"]
    L --> S
    L -.traces.-> F["📡 Langfuse<br/>Latency · Cost · Quality"]
    L -.eval.-> R["📏 RAGAS<br/>Retrieval + Answer Quality"]
    S <--> Q[("SQLite")]
```

- RAG pipeline using **ChromaDB vector search** + **Sentence Transformer embeddings** for semantic memory retrieval
- **Prompt engineering** to ground LLM answers in retrieved context and reduce hallucination
- Quality measured with **RAGAS**; **Langfuse tracing** used to debug latency, cost and response quality

`Python` `Streamlit` `ChromaDB` `Sentence Transformers` `LLMs` `RAGAS` `Langfuse` `SQLite`

---

### 🛡️ FraudShield AI: Android Malware Detection & Explainability Platform
> A GenAI-powered APK analysis platform that doesn't just flag malware, it **explains why**.

```mermaid
flowchart LR
    A["📱 APK Upload"] --> B["🔍 Static Analysis<br/>Manifest · Permissions · Code"]
    A --> C["⚙️ Dynamic Analysis<br/>Runtime · API Calls · Network"]
    B --> D["29 Engineered<br/>Features"]
    C --> D
    D --> L1["1️⃣ XGBoost Classifier"]
    D --> L2["2️⃣ Rule Engine"]
    D --> L3["3️⃣ Malware-Family Match<br/>pgvector"]
    D --> L4["4️⃣ Novelty Detection"]
    D --> L5["5️⃣ VirusTotal"]
    L1 & L2 & L3 & L4 & L5 --> T["⚖️ 5-Layer Threat Score"]
    T --> G["✨ Gemini API<br/>Explainable Report"]
    G --> UI["📊 React + TypeScript<br/>Dashboard via FastAPI"]
```

- Combines **static + dynamic analysis** with an **XGBoost** model trained on **29 engineered features**
- **5-layer threat scoring**: ML + rules + pgvector family matching + novelty detection + VirusTotal
- **Gemini API** with structured prompts produces threat reports with risk scores and security recommendations

`React` `TypeScript` `FastAPI` `PostgreSQL` `pgvector` `XGBoost` `Gemini API`

---

### 🌫️ Drone-Based AQI Monitoring & Pollution Analysis
- Drone-based IoT system for **ward-level, real-time AQI monitoring**
- ML models detect **pollution hotspots** and identify **emission sources**
- Data pipeline from drone sensors to an ML analysis layer, supporting pollution-mitigation decisions

`IoT` `Machine Learning` `Python`

---

### ⛏️ UMEED: Under-surface Mapping for Emergency Evacuation & Detection
> IoT-based mine safety system that cuts emergency response from **hours to minutes**.

```mermaid
flowchart LR
    A["📡 Vibration Sensors"] --> B["⚡ Instant Rockfall Detection"]
    B --> C["🚁 Autonomous Drone<br/>Site Inspection"]
    B --> D["⛑️ Smart Helmets<br/>Haptic Alerts + SOS"]
    C --> E["📍 Rapid Localization"]
    D --> F["🧭 GPS-Denied Positioning<br/>Evacuation Routes"]
    E & F --> G["✅ Faster Rescue"]
```

`IoT` `Embedded Systems` `Python` `Raspberry Pi`

---

## 🛠️ Tech Stack

### 🤖 LLMs & Generative AI
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-0A66C2?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-111827?style=for-the-badge)
![Embeddings](https://img.shields.io/badge/Embeddings_%26_Semantic_Search-0F766E?style=for-the-badge)
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-FF6F00?style=for-the-badge&logo=huggingface&logoColor=white)
![XAI](https://img.shields.io/badge/Explainable_AI-7C3AED?style=for-the-badge)

### 📏 LLMOps / MLOps / Evaluation
![Langfuse](https://img.shields.io/badge/Langfuse-Tracing-E11D48?style=for-the-badge)
![RAGAS](https://img.shields.io/badge/RAGAS-RAG_Evaluation-2563EB?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

### 🧪 Machine Learning
![XGBoost](https://img.shields.io/badge/XGBoost-189AB4?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Random Forest](https://img.shields.io/badge/Random_Forest-228B22?style=for-the-badge)
![NLP](https://img.shields.io/badge/NLP-4B5563?style=for-the-badge)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-4B5563?style=for-the-badge)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-4B5563?style=for-the-badge)

### 💻 Languages
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

### 🗄️ Databases, Backend & Frontend
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

### ☁️ Cloud & Hardware
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-C51A4A?style=for-the-badge&logo=raspberry-pi&logoColor=white)

---

## 🎤 Leadership: Technocrats Club, KIET

**Organizer & Core Member** (2024 – Present)

- Planned and ran **3 national-level hackathons** end to end: logistics, judging coordination and participant engagement
- Led **3+ technical events**, including workshops and coding competitions
- Worked with cross-functional teams, judges and participants to deliver on time

---

## 📊 GitHub Analytics

### 🏆 Total Contributions, Commits & More

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=Ayushvir018&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&rank_icon=github&bg_color=0D1117" alt="GitHub Stats" />
<img height="180" src="https://github-readme-streak-stats.herokuapp.com/?user=Ayushvir018&theme=tokyonight&hide_border=true&background=0D1117" alt="GitHub Streak" />

![Public Repos](https://img.shields.io/badge/dynamic/json?style=for-the-badge&color=0e75b6&label=Public%20Repos&query=public_repos&url=https%3A%2F%2Fapi.github.com%2Fusers%2FAyushvir018&logo=github)
![Followers](https://img.shields.io/github/followers/Ayushvir018?style=for-the-badge&color=0e75b6)
![Stars](https://img.shields.io/github/stars/Ayushvir018?style=for-the-badge&color=f1c40f&logo=github)

</div>

### 🧬 Profile Summary

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Ayushvir018&theme=tokyonight" width="49%" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Ayushvir018&theme=tokyonight" width="49%" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Ayushvir018&theme=tokyonight" width="49%" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Ayushvir018&theme=tokyonight" width="49%" />

</div>

### 💻 Top Languages & Contribution Graph

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ayushvir018&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&bg_color=0D1117" alt="Top Languages" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Ayushvir018&theme=react-dark&hide_border=true&area=true&custom_title=Ayush%27s%20Contribution%20Graph" alt="Activity Graph" width="100%" />

[![trophy](https://github-profile-trophy.vercel.app/?username=Ayushvir018&theme=darkhub&no-frame=true&no-bg=true&margin-w=8&column=7)](https://github.com/ryo-ma/github-profile-trophy)

</div>

---

## 🎓 Education

**B.Tech, Computer Science**: KIET Group of Institutions, Ghaziabad
📅 2024 – 2028 &nbsp;|&nbsp; 🎯 CGPA: **8.10**

---

## 🤝 Let's Connect

<div align="center">

I'm looking for a **Generative AI / ML Engineering internship**, and I'm always up for talking about RAG, LLM evaluation, IoT and building tech that matters.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayush-gupta018/)
[![Email](https://img.shields.io/badge/Send_an_Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ag7654641@gmail.com)

⭐ *If you like what you see, drop a star on my repos!* ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" />

</div>
