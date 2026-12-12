<div align="center">
 
![header](https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:00f7ff&height=220&section=header&text=MANISH%20JAISWAR&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%2FML%20ENGINEER%20%E2%80%A2%20MUMBAI%2C%20INDIA&descSize=18&descAlignY=58)
 
[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=00F7FF&center=true&vCenter=true&width=700&lines=%3E+Initializing+AI%2FML+Engineer...;%3E+Training+GPT+models+from+scratch;%3E+Building+RAG+pipelines+%26+AI+agents;%3E+Shipping+with+FastAPI+%2B+Streamlit)](https://github.com/CODE-WITH-MANISH337)
 
[![GitHub](https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=00F7FF)](https://github.com/CODE-WITH-MANISH337)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-0D1117?style=for-the-badge&logo=huggingface&logoColor=00F7FF)](https://huggingface.co/CODE-WITH-MANISH337)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=00F7FF)](https://www.linkedin.com/in/manish-jaiswar-13615b377/)
[![Email](https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=00F7FF)](mailto:manishjaiswar292@gmail.com)
 
</div>
 
---
 
## ⚡ `SYSTEM.PROFILE`
 
```python
class ManishJaiswar:
    role      = "AI/ML Engineer"
    education = "Final-year B.Sc. Data Science, Thakur Shyam Narayan Degree College (2027)"
    location  = "Mumbai, India"
    core      = ["Machine Learning", "Deep Learning", "LLMs", "REST APIs"]
    building  = ["AI solutions", "Streamlit apps", "FastAPI backends"]
    learning  = ["RAG", "AI Agents", "Agentic AI"]
    collab_on = ["Data Science", "NLP", "AI projects"]
    ask_me    = ["Python", "OOP", "TensorFlow", "SQL", "Power BI", "Data Analysis"]
 
    def mission(self):
        return "Solve real-world problems with data and scalable architecture."
```
 
---
 
## 🧠 `FLAGSHIP.MODEL` — GPT from Scratch
 
A **113M-parameter decoder-only Transformer**, architected and trained in PyTorch.
 
<div align="center">
 
| PARAMETERS | LAYERS | HEADS | d_model | STEPS | VAL LOSS | PERPLEXITY |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **113.3M** | **18** | **8** | **512** | **218.8K+** | **~3.62** | **~37.3** |
 
</div>
 
- 🌊 Streaming English Wikipedia pipeline with a custom `PackedDataset` (512-token chunks)
- 🔤 GPT-2 BPE tokenization via `tiktoken` (50,257 vocabulary)
- 🖥️ Dual-GPU training with `nn.DataParallel`, AdamW, mixed precision, gradient clipping and checkpointing
 
<!-- Add your Kaggle notebook link here -->
 
---
 
## 🚀 `PROJECT.MATRIX`
 
### 🎥 RAG YouTube ChatBot
`Python` `LangChain` `Google Gemini` `FAISS`
 
Ask questions about a video in a pipeline built to stay grounded in its transcript (English and Hindi). If the answer isn't there, it says *"I don't know"*.
 
```mermaid
flowchart LR
    A["YouTube transcript"] --> B["Chunking<br/>1000 chars, 200 overlap"]
    B --> C["Gemini embeddings"]
    C --> D[("FAISS")]
    Q["Question"] --> E["MMR retrieval, k=3"]
    D --> E
    E --> F["Gemini 2.5 Flash"]
    F --> G["Grounded answer"]
```
 
<!-- Add your repo link here -->
 
### 🗄️ Natural Language → SQLite
`Python` `LangChain` `Google Gemini` `SQLite`
 
Turns plain English into executable SQL using schema-aware few-shot prompting, runs it on the Chinook database and returns clean result rows.
 
### 🌐 English → Hindi Neural Translator
`TensorFlow` `Keras` `Streamlit` `Hugging Face`
 
Seq2Seq model with a BiLSTM encoder and Bahdanau Attention, greedy decoding, automatic model download from Hugging Face Hub, deployed on Streamlit Cloud.
 
<!-- Add your Live App and repo links here -->
 
### 🫁 Pneumonia Detection from Chest X-Rays
`Deep Learning` `TensorFlow Lite` `OpenCV`
 
Image classification pipeline with OpenCV preprocessing, quantized to a `.tflite` model under 100MB to fit cloud memory limits and speed up inference.
 
### ⚙️ Scalable Backend APIs
`FastAPI` `Pydantic` `Scikit-Learn`
 
- **Patient Management System:** strict validation, BMI calculation, health verdicts and JSON persistence
- **Customer Sentiment API:** Logistic Regression model that predicts the sentiment of customer messages
 
---
 
## 🛠️ `TECH.ARSENAL`
 
**`> languages`**
 
![Python](https://img.shields.io/badge/Python-0D1117?style=for-the-badge&logo=python&logoColor=00F7FF)
![SQL](https://img.shields.io/badge/SQL-0D1117?style=for-the-badge&logo=sqlite&logoColor=00F7FF)
 
**`> ai_ml_llm`**
 
![PyTorch](https://img.shields.io/badge/PyTorch-0D1117?style=for-the-badge&logo=pytorch&logoColor=00F7FF)
![TensorFlow](https://img.shields.io/badge/TensorFlow-0D1117?style=for-the-badge&logo=tensorflow&logoColor=00F7FF)
![Keras](https://img.shields.io/badge/Keras-0D1117?style=for-the-badge&logo=keras&logoColor=00F7FF)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0D1117?style=for-the-badge&logo=scikitlearn&logoColor=00F7FF)
![LangChain](https://img.shields.io/badge/LangChain-0D1117?style=for-the-badge&logo=langchain&logoColor=00F7FF)
![OpenCV](https://img.shields.io/badge/OpenCV-0D1117?style=for-the-badge&logo=opencv&logoColor=00F7FF)
 
**`> backend_web`**
 
![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=for-the-badge&logo=fastapi&logoColor=00F7FF)
![Flask](https://img.shields.io/badge/Flask-0D1117?style=for-the-badge&logo=flask&logoColor=00F7FF)
![Streamlit](https://img.shields.io/badge/Streamlit-0D1117?style=for-the-badge&logo=streamlit&logoColor=00F7FF)
![Pydantic](https://img.shields.io/badge/Pydantic-0D1117?style=for-the-badge&logo=pydantic&logoColor=00F7FF)
 
**`> data_viz`**
 
![Pandas](https://img.shields.io/badge/Pandas-0D1117?style=for-the-badge&logo=pandas&logoColor=00F7FF)
![NumPy](https://img.shields.io/badge/NumPy-0D1117?style=for-the-badge&logo=numpy&logoColor=00F7FF)
![Matplotlib](https://img.shields.io/badge/Matplotlib-0D1117?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-0D1117?style=for-the-badge)
![Plotly](https://img.shields.io/badge/Plotly-0D1117?style=for-the-badge&logo=plotly&logoColor=00F7FF)
![Power BI](https://img.shields.io/badge/Power%20BI-0D1117?style=for-the-badge&logo=powerbi&logoColor=00F7FF)
 
**`> mlops_tools`**
 
![MLflow](https://img.shields.io/badge/MLflow-0D1117?style=for-the-badge&logo=mlflow&logoColor=00F7FF)
![Docker](https://img.shields.io/badge/Docker-0D1117?style=for-the-badge&logo=docker&logoColor=00F7FF)
![DVC](https://img.shields.io/badge/DVC-0D1117?style=for-the-badge&logo=dvc&logoColor=00F7FF)
![Git](https://img.shields.io/badge/Git-0D1117?style=for-the-badge&logo=git&logoColor=00F7FF)
![GitHub](https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=00F7FF)
 
---
 
## 📊 `LIVE.TELEMETRY`
 
<div align="center">
 
![Stats](https://github-readme-stats.shion.dev/api?username=CODE-WITH-MANISH337&theme=tokyonight&hide_border=true&include_all_commits=false&count_private=false)
![Top Languages](https://github-readme-stats.shion.dev/api/top-langs/?username=CODE-WITH-MANISH337&theme=tokyonight&hide_border=true&layout=compact)
 
![Streak](https://streak-stats.demolab.com/?user=CODE-WITH-MANISH337&theme=tokyonight&hide_border=true)
 
</div>
 
---
 
## 📡 `OPEN.CHANNEL`
 
<div align="center">
 
**Open to collaborating on Data Science, NLP and AI projects.**
 
📧 manishjaiswar292@gmail.com &nbsp;|&nbsp; 📱 +91 8879477408
 
![Visitors](https://komarev.com/ghpvc/?username=CODE-WITH-MANISH337&color=00f7ff&style=for-the-badge&label=VISITORS)
 
![footer](https://capsule-render.vercel.app/api?type=waving&color=0:00f7ff,50:302b63,100:0f0c29&height=120&section=footer)
 
</div>
 
