## Hi, I'm Fares

I'm a **4th-year Networks & Telecommunications engineering student (RT4) at [INSAT](https://insat.rnu.tn)** (Institut National des Sciences Appliquées et de Technologie, Tunis), focused on **AI/LLM engineering and MLOps**.
I build Large Language Model (LLM) systems that solve real problems, run them on infrastructure I set up myself, and measure them on real test sets.

- **Team work:** Scrum Master of a 6-person team (padelbook-v2), two projects built in a pair with [Idriss Rebah](https://github.com/idrissrb)
- **Hands-on with:** LLM APIs and structured outputs, prompt engineering, Docker & Compose, GitHub Actions, FastAPI, Linux servers, Tailscale
- **Security background:** AI & Network Security intern at Tunisie Telecom, where I built an AI-driven SOC agent that automates security alert handling
- **Currently learning:** PyTorch, RAG, LangGraph & MCP agents, LoRA fine-tuning, MLflow, vLLM and AWS
- **Looking for:** a 14-week summer internship in AI/LLM engineering or MLOps, 1 June – 10 September 2027

---
## Tech stack

**AI & Machine Learning**

![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge&logo=openai&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

**MLOps & Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white)

**Languages, web & databases**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

---

## Featured projects

| Project | What it shows | Stack |
|---|---|---|
| **[tandhim](https://github.com/faressjebali/tandhim)** | Self-hosted LLM pipeline that reads my class's Messenger chat (70+ students, in Tunisian Darija), emails, Classroom and Drive, and turns them into one to-do list; dates are computed by code, not by the model. **95% precision on 32 hand-labelled cases (21 real conversations)**, 233 unit tests, in daily use | TypeScript · Next.js · SQLite · Gemini · Docker |
| **[table-to-till](https://github.com/faressjebali/table-to-till)** | QR ordering, a real-time staff app and a Python agent that types every order into a café's Windows till, which has no API. **60/60 orders on a till emulator, median 10.6 s**, 604 automated tests. Team of two, [live demo](https://faressjebali.github.io/table-to-till/) | TypeScript · React · Node.js · PostgreSQL · Python |
| **[job-search-portal](https://github.com/idrissrb/job-search-portal)** | Team project: I built the scrapers, the pipeline, the FastAPI + React portal and the deployment on my homelab. **~3,800 live offers refreshed 4 times a day**; my teammate's classifier reaches a macro-F1 of 0.79, against 0.58 for the job sites' own categories | Python · FastAPI · React · scikit-learn · Docker |
| **[homelab](https://github.com/faressjebali/homelab-server)** | A recycled 4 GB laptop running **11 containers** (tandhim, the job portal, a Matrix server, a camera), each with a memory cap, reachable only through Tailscale behind a ufw firewall; a full reboot brings everything back, and a watchdog I wrote after diagnosing a process leak keeps the camera alive | Ubuntu Server · Docker Compose · Tailscale |
| **[padelbook-v2](https://github.com/faressjebali/padelbook-v2)** | Team of six, **I was the Scrum Master**: 3 sprints, 86 story points, every story through a branch, a pull request and a green CI. A booking API that never double-books: **10 simultaneous bookings give 1 success and 9 conflicts**; 265 tests | Python · FastAPI · SQLite · pytest · Jira |
| **[face-auth-system](https://github.com/faressjebali/face-auth-system)** | 1:1 face verification fusing a classical recognizer (LBPH) with a deep one (FaceNet), with liveness and deepfake checks, revocable templates (BioHashing) and an AES-256-GCM vault. Thresholds calibrated on the LFW train split; **FaceNet EER 3.4% on the 1,000 LFW test pairs**, 131 tests, [browser demo](https://faressjebali.github.io/face-auth-system/) | Python · OpenCV · FaceNet · scikit-learn · pytest |

---

[LinkedIn](https://www.linkedin.com/in/fares-jebali) · [Portfolio](https://faressjebali.github.io) · fares.jebali@insat.ucar.tn
