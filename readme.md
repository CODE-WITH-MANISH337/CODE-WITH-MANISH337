<div align="center">
 
<a href="https://github.com/CODE-WITH-MANISH337">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="./dark_mode.svg">
<img alt="Manish Jaiswar, AI/ML Engineer, Mumbai" src="./light_mode.svg" width="100%">
</picture>
</a>
 
<br><br>
 
<a href="https://github.com/CODE-WITH-MANISH337"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-0B1224?style=for-the-badge&logo=github&logoColor=00F7FF"></a>
<a href="https://huggingface.co/CODE-WITH-MANISH337"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-0B1224?style=for-the-badge&logo=huggingface&logoColor=00F7FF"></a>
<a href="https://www.linkedin.com/in/manish-jaiswar-13615b377/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0B1224?style=for-the-badge&logo=linkedin&logoColor=00F7FF"></a>
<a href="mailto:manishjaiswar292@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-0B1224?style=for-the-badge&logo=gmail&logoColor=00F7FF"></a>
 
</div>
 
<br>
 
## `01 //` FLAGSHIP MODEL: GPT FROM SCRATCH
 
A decoder-only Transformer, architected and trained in PyTorch.
 
<div align="center">
 
| PARAMETERS | LAYERS | HEADS | d_model | STEPS | VAL LOSS | PERPLEXITY |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **113.3M** | **18** | **8** | **512** | **218.8K+** | **~3.62** | **~37.3** |
 
</div>
 
```mermaid
flowchart LR
    A["Wikipedia stream"] --> B["tiktoken GPT-2 BPE<br/>50,257 vocab"]
    B --> C["PackedDataset<br/>512-token chunks"]
    C --> D["18-layer Transformer<br/>2 GPUs, mixed precision"]
    D --> E["Checkpoints"]
```
 
<div align="center">
 
<a href="https://lnkd.in/d_whzyy8"><img alt="Kaggle Notebook" src="https://img.shields.io/badge/Kaggle%20Notebook-0B1224?style=for-the-badge&logo=kaggle&logoColor=00F7FF"></a>
 
</div>
 
## `02 //` PROJECT MATRIX
 
<table>
<tr>
<td width="50%" valign="top">
<h3>🎥 RAG YouTube ChatBot</h3>
<p>Answers questions from English and Hindi video transcripts using FAISS, MMR retrieval and Gemini. Says "I don't know" when the answer isn't there.</p>
<p><code>LangChain</code> <code>Gemini</code> <code>FAISS</code></p>
<p><a href="https://github.com/CODE-WITH-MANISH337/RAG-Based-YT-ChatBot"><b>▶ Code</b></a></p>
</td>
<td width="50%" valign="top">
<h3>🌐 English → Hindi Translator</h3>
<p>Seq2Seq network with a BiLSTM encoder and Bahdanau Attention. Pulls model weights from Hugging Face Hub and runs on Streamlit Cloud.</p>
<p><code>TensorFlow</code> <code>Keras</code> <code>Streamlit</code></p>
<p><a href="https://neural-machine-translation-english-to-hindi-djktxtlpqrkxpgwmhk.streamlit.app/"><b>▶ Live demo</b></a> &nbsp; <a href="https://github.com/CODE-WITH-MANISH337/Neural-Machine-Translation-English-to-Hindi"><b>▶ Code</b></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🗄️ Natural Language → SQLite</h3>
<p>Turns plain English into executable SQL with schema-aware few-shot prompting and returns result rows from the Chinook database.</p>
<p><code>LangChain</code> <code>Gemini</code> <code>SQLite</code></p>
</td>
<td width="50%" valign="top">
<h3>🫁 Pneumonia Detection</h3>
<p>Chest X-ray classifier with OpenCV preprocessing, quantized to a TensorFlow Lite model under 100MB for faster cloud inference.</p>
<p><code>Deep Learning</code> <code>TFLite</code> <code>OpenCV</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🏥 Patient Management API</h3>
<p>Strict data validation, BMI calculation, health verdicts and JSON persistence.</p>
<p><code>FastAPI</code> <code>Pydantic</code></p>
</td>
<td width="50%" valign="top">
<h3>💬 Customer Sentiment API</h3>
<p>REST API serving a Logistic Regression model that predicts the sentiment of customer messages.</p>
<p><code>FastAPI</code> <code>Scikit-Learn</code></p>
</td>
</tr>
</table>
 
## `03 //` TECH ARSENAL
 
| MODULE | LOADED |
|:---|:---|
| **LANGUAGES** | ![Python](https://img.shields.io/badge/Python-0B1224?style=flat-square&logo=python&logoColor=00F7FF) ![SQL](https://img.shields.io/badge/SQL-0B1224?style=flat-square&logo=sqlite&logoColor=00F7FF) |
| **AI / ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-0B1224?style=flat-square&logo=pytorch&logoColor=00F7FF) ![TensorFlow](https://img.shields.io/badge/TensorFlow-0B1224?style=flat-square&logo=tensorflow&logoColor=00F7FF) ![Keras](https://img.shields.io/badge/Keras-0B1224?style=flat-square&logo=keras&logoColor=00F7FF) ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-0B1224?style=flat-square&logo=scikitlearn&logoColor=00F7FF) ![LangChain](https://img.shields.io/badge/LangChain-0B1224?style=flat-square&logo=langchain&logoColor=00F7FF) ![OpenCV](https://img.shields.io/badge/OpenCV-0B1224?style=flat-square&logo=opencv&logoColor=00F7FF) |
| **BACKEND** | ![FastAPI](https://img.shields.io/badge/FastAPI-0B1224?style=flat-square&logo=fastapi&logoColor=00F7FF) ![Flask](https://img.shields.io/badge/Flask-0B1224?style=flat-square&logo=flask&logoColor=00F7FF) ![Streamlit](https://img.shields.io/badge/Streamlit-0B1224?style=flat-square&logo=streamlit&logoColor=00F7FF) ![Pydantic](https://img.shields.io/badge/Pydantic-0B1224?style=flat-square&logo=pydantic&logoColor=00F7FF) |
| **DATA** | ![Pandas](https://img.shields.io/badge/Pandas-0B1224?style=flat-square&logo=pandas&logoColor=00F7FF) ![NumPy](https://img.shields.io/badge/NumPy-0B1224?style=flat-square&logo=numpy&logoColor=00F7FF) ![Matplotlib](https://img.shields.io/badge/Matplotlib-0B1224?style=flat-square) ![Seaborn](https://img.shields.io/badge/Seaborn-0B1224?style=flat-square) ![Plotly](https://img.shields.io/badge/Plotly-0B1224?style=flat-square&logo=plotly&logoColor=00F7FF) ![Power BI](https://img.shields.io/badge/Power%20BI-0B1224?style=flat-square) |
| **MLOPS** | ![MLflow](https://img.shields.io/badge/MLflow-0B1224?style=flat-square&logo=mlflow&logoColor=00F7FF) ![Docker](https://img.shields.io/badge/Docker-0B1224?style=flat-square&logo=docker&logoColor=00F7FF) ![DVC](https://img.shields.io/badge/DVC-0B1224?style=flat-square&logo=dvc&logoColor=00F7FF) ![Git](https://img.shields.io/badge/Git-0B1224?style=flat-square&logo=git&logoColor=00F7FF) ![GitHub](https://img.shields.io/badge/GitHub-0B1224?style=flat-square&logo=github&logoColor=00F7FF) |
 
## `04 //` LIVE TELEMETRY
 
<div align="center">
 
![Stats](https://github-readme-stats.shion.dev/api?username=CODE-WITH-MANISH337&theme=tokyonight&hide_border=true&include_all_commits=false&count_private=false)
![Top Languages](https://github-readme-stats.shion.dev/api/top-langs/?username=CODE-WITH-MANISH337&theme=tokyonight&hide_border=true&layout=compact)
 
![Streak](https://streak-stats.demolab.com/?user=CODE-WITH-MANISH337&theme=tokyonight&hide_border=true)
 
</div>
 
## `05 //` OPEN CHANNEL
 
<div align="center">
 
**Open to collaborating on Data Science, NLP and AI projects.**<br>
Ask me about Python, OOP, TensorFlow, SQL, Power BI and data analysis.
 
📧 manishjaiswar292@gmail.com &nbsp;|&nbsp; 📱 +91 8879477408
 
![Visitors](https://komarev.com/ghpvc/?username=CODE-WITH-MANISH337&color=0B1224&style=for-the-badge&label=VISITORS)
 
</div>
 
