<div align="center">

# Hi, I'm Ramin Fathi 👋

**Data & AI Engineer · Python & Go Backend Developer · Railway Control & Signaling Researcher (M.Sc., IUST)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-raminfathi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/raminfathi)
[![TRR 2026 Paper](https://img.shields.io/badge/TRR_/_SAGE_2026-Paper-f59e0b?style=for-the-badge&logo=googlescholar&logoColor=white)](https://doi.org/10.1177/03611981261448537)
[![Email](https://img.shields.io/badge/Email-raminfathi16%40gmail.com-10b981?style=for-the-badge&logo=gmail&logoColor=white)](mailto:raminfathi16@gmail.com)

</div>

---

### About Me
- 🔭 **Data & AI Engineer** building scalable Python ETL pipelines, hybrid Data Lakes (`PostgreSQL/pgvector`, `MongoDB`, `MinIO`), and LLM / `BGE-M3` semantic entity resolution systems across **2M+ records**.
- 🚆 **M.Sc. in Railway Control & Signaling** (*Iran University of Science and Technology — Outstanding Student*), translating peer-reviewed railway safety & computer vision research into open-source engineering software.
- ⚙️ Passionate about **CPU-optimized Computer Vision (ONNX/YOLO)**, **Go & Python Backend Engineering**, **ETCS L2/Interlocking (IXL), Train Performance Simulation (TPC/ATO), Operations Research (OR-Tools) & Safe-RL**, and **Dockerized Linux systems**.

---

### Flagship Open-Source Projects

#### 🚆 Railway Engineering & Signaling Suite

| Project | Domain | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| [**RailCore**](https://github.com/raminfathi/RailCore) | **Vital IXL, ETCS L2 RBC & AI Dispatching Platform** | `Go` `Python` `FastAPI` `React` `TypeScript` `OR-Tools` `Docker` | Strict Vital/Non-Vital architecture with zero-dep Go Electronic Interlocking, ETCS L2 RBC & HIL/PLC bridge, NetworkX auto-signaling CAD (`railML 3.2`), bilingual CTC HMI, Iran 6-corridor OCC map, CP-SAT rescheduler & Action-Masked Safe-RL Lab |
| [**RailMotion**](https://github.com/raminfathi/RailMotion) | **Train Performance Calculator (TPC), ETCS/ATP & ATO Eco-Driving** | `Go` `Fiber` `WebSocket` `React` `TypeScript` `Tailwind` `Docker` | High-speed RK4 longitudinal dynamics engine with exact Davis resistance, cubic balancing speed ($V_{\text{bal}}$), ruling grade ($Q_{\max}$), diesel BSFC & electric regen energy models, ETCS braking supervision curves (`Permitted/SBI/EBI`), ATO coasting optimizer & live interactive Cab DMI |
| [**RailSight**](https://github.com/raminfathi/railsight) | **Cab-View Railway ADAS & ETCS DMI** | `Python` `FastAPI` `ONNX` `React` `TypeScript` `SQLite` `Docker` | Dual-ONNX CPU perception (`114ms`), `1435mm` monocular depth & curved BEV radar, SPAD vs. `NLine` filtering, UIC braking physics coupled to **TRR 2026** Weather Stress Lab |
| [**RailVigil**](https://github.com/raminfathi/RailVigil) | **In-Cab Driver Vigilance & Digital Sifa** | **Go, Fiber, Python, MediaPipe, SQLite, React, TS** | **Vital/Non-Vital separation, UIC 641 Sifa, PERCLOS P80, XAI, Hash-Chained JRU** |
| [**RailGuard Pro**](https://github.com/raminfathi/RailGuard) | **Railway Safety & Brake Calculator** | `Go` `Fyne v2` `SQLite` | Cross-platform (Desktop & Android) engineering tool for pre-departure freight train inspections, hazmat compliance & UIC braking percentage calculation |

#### 🛠️ Systems, IoT & General Engineering

| Project | Domain | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| [**SentryGo**](https://github.com/raminfathi/sentrygo) | **Smart Home RTSP Surveillance System** | `Go` `FFmpeg` `RTSP` `Web` | Lightweight self-hosted 24/7 MKV camera monitoring with authenticated low-latency web dashboard & instant Telegram / Bale / SMS burst-motion alerting |

---

### Selected Publications

1. **Enhancing Rail Obstacle Detection Systems: Optimizing Accuracy in Adverse Weather Conditions**  
   *Transportation Research Record (TRR / SAGE Publications), 2026* — [DOI: 10.1177/03611981261448537](https://doi.org/10.1177/03611981261448537) · Companion Code: [RailSight](https://github.com/raminfathi/railsight)
2. **Detecting Train Driver Drowsiness Using Deep Learning Approach**  
   *International Journal of Railway Research (IJRARE), Iran University of Science and Technology, 2026* — [DOI: 10.22068/ijrare.344](https://dx.doi.org/10.22068/ijrare.344)
3. **Improving Accuracy and Speed of Obstacle Detection in Front of Trains Using YOLOv8-Segmentation**  
   *Civilica, 2023* — [Paper Link](https://civilica.com/doc/2307873)
4. **Software Design for Pre-departure Testing and Inspections of Freight Trains**  
   *Civilica, 2023* — [Paper Link](https://civilica.com/doc/1708472) · Companion App: [RailGuard Pro](https://github.com/raminfathi/RailGuard)

---

### Core Tech Stack

**Languages & Backend:**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat-square&logo=google&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

**AI, Vision & Data Engineering:**  
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![LLMs & Embeddings](https://img.shields.io/badge/LLMs_%26_BGE--M3-8B5CF6?style=flat-square)
![PostgreSQL pgvector](https://img.shields.io/badge/PostgreSQL_16_(pgvector)-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![OR-Tools](https://img.shields.io/badge/OR--Tools-4285F4?style=flat-square&logo=google&logoColor=white)

**Infrastructure & Tools:**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
