# Hello, I'm Ethan Silverthorne

[Visit my Website](https://www.ethansilverthorne.com)

💻 **Software Engineer | B.S. Computer Science, Purdue University (Dec 2026)**  
🚀 Builder of scalable apps, AI pipelines, and seamless user experiences  
🎯 Full-time Software Engineer at **IBM** starting January 2027

---

## 🔥 About Me
- 🎓 Graduated from **Purdue University** in **December 2026** with a B.S. in Computer Science, **3.5 GPA**, and minors in **Mathematics** & **Management**
- 🎯 Starting as a full-time Software Engineer at **IBM** in **January 2027**
- 📱 Founder & Software Engineer at **KTAI**, building **[Kintec AI](https://apps.apple.com/us/app/ai-fitness-app-exercaise/id6745973398)** — an AI-powered physical therapy and recovery platform on the **App Store** & **Play Store**
- 💡 Cofounded Kintec AI with Tyson Magee (DNP, FNP-BC) and Kayden Froebe: **1000+ users**, recurring contracts with **2 clinics**, **$6000+ revenue**, **30+ production releases**, and a **5.0 App Store rating**
- ⚡ Passionate about designing **high-performance, scalable systems** that solve real-world problems

---

## 🛠️ Tech Stack
**Languages:** Python · Java · TypeScript · JavaScript · C++ · C# · SQL · HTML/CSS  
**Frameworks:** React Native · Node.js · Express.js · Tailwind CSS · Zustand · PyTorch  
**Tools & Platforms:** AWS · Docker · Terraform · Firebase · Firestore · GitHub Actions · PostgreSQL · Linux · OpenAI API · RevenueCat · Expo  
**AI / ML:** RAG · Vector Embeddings · Ollama · vLLM · MCP · Hugging Face · IBM Granite · Scikit-learn · NumPy · Pandas · TensorFlow Lite  
**Concepts:** OOP · Software Engineering · ML/AI Pipelines · Serverless Architecture · System Design · CI/CD  

---

## 🚀 Featured Projects

### 📱 [Kintec AI](https://apps.apple.com/us/app/ai-fitness-app-exercaise/id6745973398) | [Play Store](https://play.google.com/store/apps/details?id=com.workout.exercaise)
> *AI-powered physical therapy and recovery platform that guides patients through rehab programs. Serving 1000+ users and sold to 2 clinics.*

I designed, built, and shipped everything:
Product direction and feature decisions
Mobile app architecture (React Native + Expo Router)
Backend systems (Firebase Auth, Firestore, Cloud Functions) and a migration toward a HIPAA-aligned AWS backbone
Fault-tolerant LLM workflows for personalized program generation (JSON schema validation, retries, and model fallbacks)
Subscription payments and lifecycle management (RevenueCat)
Analytics, crash reporting, and production monitoring
App Store and Play Store review, compliance, and launch — 30+ production releases
Building Kintec AI forced me to stop thinking in features and start thinking in systems:
reliability, scalability, failure modes, and user trust.

---

### 📄 [Bobvengers Sales Intelligence](https://www.youtube.com/watch?v=Z4McXVeVfp4)
> *Enterprise document assistant built at IBM’s ATX Bobathon and adopted into production by IBM’s sales team.*

Lets sales reps ask internal documents questions in plain English and get sourced answers mid-call.

**Python · MCP · RAG · Ollama · Vector Embeddings**

---

### 🗑️ [BinSight](https://github.com/emsilver987/binsight-ml) | [Demo](https://www.youtube.com/watch?v=dSpiFUf6V1c)
> *A tabletop smart sorting bin that names an item’s material and maps it to recycle, trash, compost, or special.*

Hold an item in front of the camera and an int8 MobileNet running on a Seeed XIAO ESP32-S3 names the material, then a rules table maps it to a disposal stream. An Arduino Uno shows the stream and the model’s confidence on a 16-by-2 LCD, and opens a lid only when the score clears that stream’s threshold. On a held-out test set, material macro F1 is 0.714 and stream macro F1 is 0.837.

**ESP32-S3 · TensorFlow Lite · MobileNet · Arduino · Keras**

---

### ⚡ [FastCoder](https://github.com/emsilver987/fastcoder) | [Report](https://github.com/emsilver987/fastcoder/blob/main/Final_Project_Report.pdf)
> *A small GPT trained from scratch for local Python code completion, with inference engines that measure KV caching, int8 quantization, and speculative decoding on a CPU.*

The main model is 5.3 million parameters. Completions from it are not useful in an editor; the point of the project is the engines and the measurements. On a CPU run, KV cache raised greedy decode from 231 tok/s to 359 tok/s with identical quality. Int8 cut stored weights from 21.2 MB to 13.9 MB with almost no perplexity change. Speculative decoding matched the cached engine token for token, but stayed slower than the KV-cache baseline at this size.

**Python · PyTorch · Transformers · KV Cache · Quantization**

---

### 📋 [Pipeline Scout](https://apps.apple.com/us/app/pipeline-scout-job-tracker/id6807587001) | [Play Store](https://play.google.com/store/apps/details?id=com.silverthorneapps.jobtracker&hl=en_US)
> *A private job-search workspace on the App Store and Google Play.*

Paste a posting, or a photo of a tracking sheet, and the company and role land in the pipeline. It follows each role through recruiter screens, interviews, and an offer, then shows conversion, timing, and where the search slows down. Live openings are scored against the roles, locations, and pay you set.

[Silverthorne Apps](https://silverthorneapps.com/)

---

### 🤖 [AI Model Catalog CLI](https://github.com/emsilver987/CS450_Team_Repo)
> *Command-line tool for evaluating the trustworthiness of open-source AI/ML models.*

The **AI Model Catalog CLI** assesses models from **GitHub** and **Hugging Face** by calculating a weighted **NetScore** across eight dimensions — from documentation and licensing to dataset quality and maintainability — helping teams make informed decisions about model adoption.

#### 🧠 My Role
- **Backend Developer & API Integrator**  
- Built scalable **Python modules** for GitHub and Hugging Face API integration  
- Implemented **LLM-enhanced scoring** using the **Purdue GenAI Studio API**  
- Added **parallelized metric computation** and **auto-grader NDJSON output**  
- Contributed to **CI/CD setup**, debug logging, and configuration

#### ⚙️ Key Features
- 🔍 Dual-source model analysis (GitHub & Hugging Face)  
- 🧮 8-dimensional trustworthiness scoring system  
- 🧠 LLM-powered README & metadata evaluation  
- ⚡ Parallel metric processing with built-in rate limiting  
- 🧰 Auto-grader & NDJSON output for reproducible scoring  

#### 🧩 Tech Stack
**Python · GitHub API · Hugging Face API · Purdue GenAI Studio API · Pytest · Pre-commit · CI/CD**

---

### 🎲 [Casino Simulator](https://github.com/emsilver987/Casino)
> *Object-oriented casino simulation demonstrating clean architecture and extensibility.*

- Designed **40+ OOP classes** (Blackjack, Poker, etc.)  
- Scalable architecture → easily add new games with minimal refactoring  
- Emphasizes **encapsulation**, **design patterns**, and **modular design**

---

### 🧪 [IBM ML Certificate Projects](https://github.com/emsilver987/Machine-Learning-Python-IBM)
> *Applied machine learning concepts through IBM’s AI Engineering specialization.*

- Completed **20+ ML projects** using Python, NumPy, and Pandas  
- Implemented **supervised & unsupervised models**, evaluation metrics, and ML pipelines  

---

## 🌐 Connect with Me
-  [**LinkedIn**](https://www.linkedin.com/in/ethan-silverthorne/)    
- [Visit my Website](https://www.ethansilverthorne.com)
- **emsilver987@gmail.com**
