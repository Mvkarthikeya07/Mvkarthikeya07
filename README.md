<div align="center">

<!-- Animated Gradient Wave Hero Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050811,45:0c4a6e,100:312e81&height=210&section=header&text=Mannava%20Venkata%20Karthikeya&fontSize=38&fontColor=38BDF8&fontAlignY=38&desc=AI%2FML%20Engineer%20%E2%80%A2%204%20Published%20Patents%20%E2%80%A2%205%20Journal%20Papers%20%E2%80%A2%2040%2B%20Projects&descAlignY=62&descSize=16&animation=fadeIn" width="100%" alt="Hero Wave Banner" />

<!-- Animated Live Typing Terminal Subheader -->
<a href="https://github.com/Mvkarthikeya07/Portfolio">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=900&color=38BDF8&center=true&vCenter=true&width=860&lines=%3E_Building+Real-Time+Edge+Computer+Vision+%26+ADAS+Perception+(91%25+mAP);%3E_Architecting+Cognitive+World+Models+%26+Multi-Agent+Concurrency+Control;%3E_4+Published+Indian+Patents+%7C+5+Peer-Reviewed+Papers+(93%2F100+IJERT);%3E_National-Level+Table+Tennis+Athlete+%E2%80%A2+India+Rank+%235+%E2%80%A2+Full+Scholarship" alt="Animated Typing SVG" />
</a>

<br/>

**B.Tech CSE (Artificial Intelligence & Machine Learning) · SRM Institute of Science and Technology (`8.80 / 10 CGPA`)**

<br/>

[![3D Portfolio](https://img.shields.io/badge/3D_Interactive_Portfolio-Explore_Lab-0ea5e9?style=for-the-badge&logo=threedotjs&logoColor=white)](https://github.com/Mvkarthikeya07/Portfolio)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/m-v-karthikeya-b26a2131b/)
[![Email](https://img.shields.io/badge/Email-mvkarthikeya2005%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mvkarthikeya2005@gmail.com)
![Profile Views](https://komarev.com/ghpvc/?username=Mvkarthikeya07&style=for-the-badge&color=818cf8&label=LAB+VISITORS)

</div>

<!-- Animated Laser Divider -->
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider" />

### ⚡ Executive Telemetry

> I take AI systems from **research formulation and patentable architecture** to **evaluated, real-time deployed software** across Computer Vision, Multi-Agent Orchestration, Edge Biometrics, Cognitive World Models, and Explainable AI.

| Published Patents | Peer-Reviewed Papers | End-to-End Projects | Industry Internships | Hackathons | Minor Project Score |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **4** *(All Published)* | **5** *(93/100 IJERT)* | **40+** *(Open Source)* | **5** *(On-site & Remote)* | **6** *(National & Intl.)* | **99 / 100** |

---

### 🛡️ Published Indian Patent Applications (2026)

| Application / Pub. No. | Invention & Core Technical Architecture | Filed / Status |
| :--- | :--- | :---: |
| **`202641094118`** | **Secure, Session-Gated, Real-Time Indoor Object Detection** — Post-inference semantic class-whitelist filtering (zero retraining) coupled with route-independent cryptographic session gating across continuous multipart streams & REST endpoints over a singly-loaded multi-threaded model. | Aug 4, 2026 · **Published** |
| **`202641094119`** *(Sole Inventor)* | **Dependency-Aware Concurrency Control for Multi-Agent Computing Systems** — Field-level dependency graphs, optimistic concurrency control (OCC), copy-on-write (CoW) state isolation, multimodal confidence normalization, and bounded agent invocation cascades. | Aug 4, 2026 · **Published** |
| **`202641083844`** | **AEGISAI: Offline Biometric Authentication System** — Edge CPU-based neural face recognition with multi-stage liveness detection, adaptive authentication, and resilience against presentation & replay attacks. | Jul 31, 2026 · **Published** |
| **`202641039229`** *(`IN202641039229 A1`)* | **Autonomous Driving & Advanced Driver Assistance Systems (ADAS)** — Multi-sensor perception, computer vision, trajectory planning, and intelligent decision-making for vehicle safety and navigation. | Mar 27, 2026 · **Published** |

---

### 🚀 Flagship Systems *(Pinned Below)*

#### 1. `MHPF` — Modular Hybrid Perception Framework *(ADAS & Autonomous Driving)*
> **91% mAP@0.5 · 86% Lane mIoU · <35 ms Latency @ 28 FPS (Edge GPU) · Zero LiDAR · 99/100 Minor Project · Tata InnoVent-27**
- **Core Innovation — CDAF (Confidence-Driven Adaptive Fusion)**: Dynamically shifts perception authority in real time between classical computer vision (`CLAHE → Adaptive ROI → BEV → Sliding Window → Polynomial Fit`) and `YOLOv8s` based on live environmental confidence scoring.
- **Validation & IP**: Validated across **45+ real-world driving scenarios**, deployable on **NVIDIA Jetson Orin** & **Qualcomm SA8155P** automotive SoCs, awarded **99/100** at SRM IST, and published as Indian Patent **`IN202641039229 A1`**.

#### 2. `NEXUS-DMS` — Multimodal AI Driver Vigilance Framework *(Road Safety)*
> **25–30 FPS on Standard CPU · 468-Point MediaPipe FaceMesh + YOLOv8 · 5-Layer False-Positive Filter · Twilio GPS/SMS**
- **Multimodal Detection**: Computes Eye Aspect Ratio (`EAR < 0.25` for 15 frames), Mouth Aspect Ratio (`MAR ≥ 0.65` yawn gate), 4-point head-pose distraction (`|Δx| > 0.03`), and `YOLOv8` COCO-67 phone detection with **5 independent false-positive guards** (aspect ratio, min area, face IoU `> 0.35`, yawn suppression gate, confidence floor `≥ 50%`).
- **Staged Escalation & GPS Cascade**: `t = 2.0s` non-blocking `pyttsx3` voice warning → `t = 3.5s` persistent looping Pygame buzzer (silences only when eyes reopen) → `t = 5.0s` emergency Twilio SMS with 3-provider GPS cascade (`ip-api.com → ipinfo.io → geocoder`) + Google Maps deep-link + Flask analytics dashboard.

#### 3. `CityVerse` — Cognitive World Model for Autonomous Smart Cities *(Digital Twin & Planning)*
> **RSSM (GRU + 64D Latent) · 100-Rollout MCTS Policy Planner · 6 Live APIs across 27 Global Cities · Zero Synthetic Jitter**
- **World Model & MCTS Core**: Compresses `[1, 128]` live telemetry into a 64-dim latent state via a 3-layer MLP encoder + GRU dynamics (`StateDecoder` over **31 metrics** across 8 urban domains), paired with a **100-iteration UCB1 MCTS planner** exploring 24 interventions across 10 counterfactual scenarios.
- **v2.1 Data Honesty Protocol**: Streams live physical telemetry concurrently (`asyncio + aiohttp`) from **TomTom Traffic**, **OpenAQ v3**, **US EIA**, **USGS Water**, **Socrata 911**, and **NASA Earthdata**, alongside PyTorch LSTM 24–168h forecasts and `YOLOv8s` live MJPEG traffic analytics.

#### 4. `FINSAGE AI` — Autonomous Multi-Agent Financial Intelligence Platform *(SBI Hackathon 2026)*
> **5-Agent LLM Orchestration · Gemini 2.5 Flash Vision Statement OCR · 30-Year Financial Digital Twin · What-If Simulator**
- **Multi-Agent Pipeline**: Routes interactions across specialized **Understanding**, **Recommendation**, **Planning**, **Engagement**, and **Orchestrator** agents to extract financial profiles naturally through conversation without form friction.
- **Core Capabilities**: Upload bank statement photos/CSVs for **Gemini Vision OCR** auto-categorization and statistical anomaly/fraud detection (`2σ+`), simulate 30-year net-worth & retirement trajectories, test loans/SIPs in the **What-If Simulator**, and build habits via gamified XP/streak challenges.

#### 5. `J.A.R.V.I.S` — Autonomous AI Desktop Assistant *(OSC AI Build 1.0 Shortlisted)*
> **Claude LLM Multi-Step Reasoning · ~1s End-to-End Latency · Always-On Wake Word · Full OS & Browser Automation**
- **Event-Driven Agent**: Pairs always-on `"Hey Jarvis"` wake-word detection + Google STT + offline `pyttsx3` (~50ms output) with **Claude LLM** intent planning to execute multi-step OS workflows (`apps`, `files`, `mouse/keyboard`, `WhatsApp Web`, `YouTube element targeting`, `Weapon Mode`, and Windows Registry fuzzy app discovery).
- **Competition Validation**: Shortlisted across **both Idea Submission and Build Phase elimination rounds** at **OSC AI Build 1.0** (*AI for Builders*).

#### 6. `SmartAttend` — Mobile Face Recognition Attendance System *(Edge Security & EdTech)*
> **YOLOv8s-Face + LBPH · 7/10 Temporal Consensus Filter · Auto-Retraining · Salted SHA-256 + OTP · Mobile MJPEG**
- **Anti-Jitter Recognition**: Combines custom `yolov8s-face` localization with OpenCV `LBPH` recognition behind a **7-of-10 sliding-window voting filter** and background auto-retraining upon capturing 10 student samples.
- **Full Multi-Role Platform**: Dedicated **Admin / Faculty / Student** Flask portals backed by **MySQL**, timetable-aware `PRESENT / LATE / ABSENT` automation, cryptographic `secrets` OTP + salted SHA-256 auth, Twilio SMS/SMTP alerts, and mobile front-camera MJPEG streaming.

---

### 📚 Peer-Reviewed Journal Publications

1. **A Data-Driven Framework for Student Retention and Academic Risk Prediction using Machine Learning**  
   *International Journal of Engineering Research & Technology (IJERT)* · Apr 2026 · **`93/100` Peer Review Score** · [Read Paper ↗](https://www.ijert.org/a-data-driven-framework-for-student-retention-and-academic-risk-prediction-using-machine-learning-ijertv15is040138)
2. **An Explainable Deterministic Framework for Preventive Health Risk Stratification with Multilingual Decision Support for Low-Resource Environments**  
   *Indian Journal of Computer Science and Technology (INDJCST)* · Mar 2026 · [Read Paper ↗](https://www.indjcst.com/archives/paper-details?paperid=290&papertitle=an-explainable-deterministic-framework-for-preventive-health-risk-stratification-with-multilingual-decision-support-for-low-resource-environments)
3. **A Machine Learning-Based Approach for Automobile Price Prediction**  
   *International Journal of Research and Analytical Reviews (IJRAR)* · Dec 2025 · [Read Paper ↗](https://www.ijrar.org/viewfull.php?p_id=IJRAR25D2970)
4. **Predictive Modeling of Wine Quality Using Advanced Machine Learning Techniques**  
   *IJIRT (Vol. 12, Issue 6)* · Nov 2025 · [Read Paper ↗](https://ijirt.org/article?manuscript=187067)
5. **Comparative Analysis of User-Based and Item-Based Collaborative Filtering Using the MovieLens Dataset**  
   *IJIREEICE (Vol. 13, Issue 11)* · Nov 2025 · [Read Paper ↗](https://ijireeice.com/papers/comparative-analysis-of-user-based-and-item-based-collaborative-filtering-using-the-movielens-dataset/)

---

### 💼 Industry Experience & National Competitions

<details open>
<summary><b>5 Industry Internships — Computer Vision, Machine Learning & Enterprise DBMS</b></summary>

- **InTakeoff** · *Machine Learning Intern* (Remote · Apr–Jun 2026) — Applied Python ML pipelines; Internship Completion Certificate.
- **Embsys Intelligence Pvt Ltd** · *Computer Vision Intern* (On-site, Chennai · Feb–Apr 2026) — Production computer vision & YOLOv8 object detection pipelines.
- **SkillFied Mentor** · *Machine Learning Engineer Intern* (Remote · Dec 2025–Jan 2026) — Healthcare & environmental regression modeling (`R²`, `RMSE`) and Flask deployment.
- **InternPe** · *AI/ML Intern* (Remote · Nov–Dec 2025) — Feature engineering and comparative ML model benchmarking.
- **Rashtriya Ispat Nigam Limited (RINL)** · *Database Management System Intern* (On-site, Visakhapatnam · Dec 2024–Jan 2025) — Enterprise SQL & ERP database workflows.

</details>

<details>
<summary><b>6 Hackathons & 21+ Verified Credentials (NPTEL 98% · Docker/K8s · Microsoft · Cisco · AWS/IBM)</b></summary>

- **Tata Technologies InnoVent-27** (2026): National Innovation Challenge (671+ colleges, 20,000+ innovators) — *AI at the Edge (ADAS)*.
- **OSC AI Build 1.0** (May–Jun 2026): Shortlisted across both Idea & Build elimination checkpoints with *J.A.R.V.I.S*.
- **HACKELITE 2026** (Feb 2026): **Certificate of Merit**, 24-Hour Hackathon, SRM IST (`SRMIST-FET- VDP/HACKELITE- 2026/Final/ 48`).
- **SBI Hackathon 2026** (Global Fintech Fest): Built *FINSAGE AI* multi-agent banking platform.
- **AXIOML 2026** (Feb 2026) & **INNOCLASH'26** (Feb 2026, 24-hr International SDG Hackathon).
- **Selected Certifications**: *Programming in Java – NPTEL Elite (98%)* · *Introduction to Machine Learning (NPTEL IIT Kharagpur)* · *Docker & Kubernetes Zero to Hero (33h)* · *A Deep Understanding of Deep Learning (Udemy)* · *Generative AI with LLMs (AWS & DeepLearning.AI)* · *Introduction to Neural Networks (Johns Hopkins)* · *SOAR – AI to be Aware (Microsoft)* · *Introduction to Modern AI (Cisco)* · *Machine Learning & AI (Vodafone Idea Foundation)* · *IBM Data Science & GenAI* · *Compiler Design (European Open University)* · *IoT 201 (Infosys Springboard)*.

</details>

---

### ⚙️ Core Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,java,c,js,mysql,sqlite,pytorch,opencv,sklearn,flask,docker,kubernetes,threejs,git,github,vscode&perline=8" alt="Tech Stack Icons" />

</div>

---

### 🏓 Athletic Discipline & Honors

- **National & International Table Tennis Athlete**: **India Rank #5** (CBSE Nationals, 2022) · Represented **India** at an international tournament in **Japan** · Represented Andhra Pradesh across **15+ National Championships** · **SGFI Champion** (`1st Place` 2018, 2020; `3rd Place` 2019, 2021) · **6 Sub-Junior State Titles** (2020).
- **Scholarships**: **Full Sports Scholarship** for B.Tech at SRM IST, Chennai & Merit-Based Sports Scholarship (Grades 9–12).
- **Community Service**: 6-month volunteer engagement with **Sri Aravinda Educational Society** (donated two applied projects supporting school operations and students).

---

### 📈 Live GitHub Analytics

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com?user=Mvkarthikeya07&theme=tokyonight&hide_border=true&background=050811&ring=38BDF8&fire=34D399&currStreakLabel=38BDF8" height="165" alt="GitHub Streak" />
<img src="https://github-readme-stats.vercel.app/api?username=Mvkarthikeya07&show_icons=true&theme=tokyonight&hide_border=true&bg_color=050811&title_color=38BDF8&icon_color=818CF8&text_color=E2E8F0" height="165" alt="GitHub Stats" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Mvkarthikeya07&bg_color=050811&color=38BDF8&line=818CF8&point=34D399&area=true&hide_border=true" width="95%" alt="Contribution Activity Graph" />

</div>

<!-- Animated Footer Wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:312e81,55:0c4a6e,100:050811&height=110&section=footer" width="100%" alt="Footer Wave" />
