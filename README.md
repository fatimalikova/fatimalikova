# Fatima Malikova

**Computer Engineering Student · Backend Engineer → Applied AI (Computer Vision, NLP, Reinforcement Learning)**

---

## Focus Areas

```mermaid
flowchart LR
    A["Backend Engineering<br/>ASP.NET Core · C# · SQL Server"] --> C["Applied AI Systems"]
    B["Machine Learning<br/>Python · PyTorch · TensorFlow"] --> C
    C --> D["Computer Vision<br/>YOLOv8 · OpenCV"]
    C --> E["NLP<br/>NLTK · TF-IDF"]
    C --> F["Reinforcement Learning<br/>SAC · Reward Modeling"]
    F --> G["Research Direction:<br/>Preference-Based RL"]
```

---

## Tech Stack

| Area | Technologies |
| --- | --- |
| **Languages** | C#, Python, Java, C++, JavaScript |
| **Backend** | ASP.NET Core Web API, ASP.NET Core MVC, REST API, Entity Framework Core, SignalR, FastAPI |
| **AI / ML** | PyTorch, TensorFlow, scikit-learn, NumPy, Pandas, OpenCV, YOLOv8, NLTK, Gymnasium, Stable-Baselines3 |
| **Database** | SQL Server, SQLite |
| **Frontend** | HTML, CSS, JavaScript, React |
| **Tools** | Git, GitHub, Postman, Jupyter, Flask, Docker, GitHub Copilot |

---

## Selected Projects

### Preference-Based Reward Learning for RL (PEBBLE-Inspired)
*Independent Research · Python, PyTorch, C#/ASP.NET Core*

- Implemented a simplified reproduction of **PEBBLE** (Lee et al., ICML 2021), training a
  Bradley-Terry reward model from pairwise preference labels over RL trajectory clips.
- Built a full RL pipeline (Gymnasium, Stable-Baselines3, PyTorch): trained baseline **SAC** agents
  on continuous control (Pendulum-v1), extracted trajectory clips, and trained a reward model
  reaching **0.978 Pearson correlation** with ground-truth reward.
- Designed a companion web application (C#/ASP.NET Core) to collect real human preference labels,
  connected to the training pipeline through a JSON-based data flow.
- Identified and documented a systematic **human labeling bias**: the best clip by true reward was
  rejected in 100% of comparisons regardless of on-screen position — released as an open-source
  finding with full analysis and visualizations.

```mermaid
flowchart LR
    S["SAC Agent<br/>Pendulum-v1"] --> T["Trajectory Clips"]
    T --> W["Web App<br/>C# / ASP.NET Core"]
    W --> P["Human Preference Labels<br/>(JSON)"]
    P --> R["Bradley-Terry<br/>Reward Model"]
    R --> M["r = 0.978 vs.<br/>ground-truth reward"]
    R --> B["Documented<br/>labeling bias"]
```

---

### UAV Ballistic Targeting System
*Research Lab Project · Scopus-indexed · Python, OpenCV, Applied ML, Physics Modeling*

- Developing a trajectory-based targeting system for a projectile released from a UAV, computing
  release parameters that achieve a specified target impact angle.
- Implemented a **ballistic physics model** and generated a trajectory dataset, then trained an
  **ML model** to predict the landing point from release parameters.
- Added **ArUco marker detection** (OpenCV) for vision-based target localization, integrated with a
  mission script and a release-test module.
- Co-authoring the accompanying research paper for submission to *Advances in Military Technology (AIMT)*.
- Repository: [fatimalikova/UAV](https://github.com/fatimalikova/UAV)

---

### SmartTransit Baku — Smart Transit & Crowdsourcing Engine
*Digital Challenge Azerbaijan 2026 (Semi-finalist) · Team Project · Python, FastAPI, React, SQLite, Docker*

- Working prototype that tackles overcrowded and empty bus lines during Baku's rush hours, with a
  **passenger module** (live bus positions, ETA, crowd-level reports) and an **operator module**
  (crowd heatmap, anomaly alerts, extra-bus recommendations).
- Built on real open data from opendata.az: **233 bus lines** and **3,490 stops**, with about 980 buses
  simulated along real street geometry.
- Crowdsourced live GPS ("I'm on this bus"): the passenger's phone becomes the bus's live position,
  snapped to the route line, since Baku has no open real-time bus GPS feed.
- Rule-based analytics engine: weighted crowd scoring, anomaly detection, ETA calculation (including
  circular routes), and spam protection with a verified-report points system.
- Backed by 57 automated tests; shipped with Docker support and Swagger API docs.
- Repository: [ElgunTech/team1-smart-transit-baku](https://github.com/ElgunTech/team1-smart-transit-baku)

### PaniGo — Urban Crisis & Crowd Evacuation Engine
*Digital Challenge Cup · Team Project · React, TypeScript, Node.js, Socket.IO, SQLite, Docker*

- Real-time crisis-response system for earthquakes, floods, and industrial accidents: routes citizens to the
  nearest safe shelter, collects **SOS signals**, and surfaces crisis hotspots to dispatchers.
- **Citizen app:** live shelter occupancy, pedestrian evacuation routing, one-tap SOS with live responder
  tracking, and automatic re-routing when a road closes or a shelter fills up.
- **Dispatcher center:** live SOS stream, one-click nearest-unit assignment with road-based ETA, and a
  critical-crisis algorithm that triggers a red alert.
- Built on real Baku data (opendata.az, OpenStreetMap); includes accessibility mode, offline fallback routing,
  and rate limiting against SOS flood attacks.
- **My role:** QA, testing, and AI documentation (112 automated tests, load and flood tests).
- Repository: [ElgunTech/panigo](https://github.com/ElgunTech/panigo)

---

### Manext — AI-Assisted Urban Accessibility Reporting

*"İnsanyönümlü şəhərlər" Hackathon (MSİM × Gənclər Fondu) · Hilton Baku · 11–13 Nov 2026 · Team Lumora (5 members) · Python, FastAPI, JavaScript, Leaflet, SQLite*

- **Problem:** People with mobility limitations often discover barriers (stairs without an accessible alternative, blocked ramps, damaged sidewalks) only once they arrive, because accessibility information about urban infrastructure is missing or scattered.
- **Solution:** Built a map-first, AI-assisted web platform where a citizen reports a barrier in seconds with just **a location and one photo** (*Spot it → Snap it → Map it*). A vision-language model assesses the image, and the report is placed on an interactive map.
- **Architecture:** **FastAPI** backend (reporting API, rule-based eligibility and XP logic, **SQLite**) with a vanilla-JavaScript frontend using **Leaflet + OpenStreetMap**. AI image analysis is kept separate from reward decisions.
- **Key features:** AI-assisted reporting without manual categorization, provisional **+10 XP** incentives, a review-aware workflow for uncertain AI results, and complaint drafting for official channels.
- **Responsible AI:** AI acts as an assistant, not an inspector; rewards are provisional and complaints are never submitted to government systems automatically.
- Repository: [ayselmsyv/Manext](https://github.com/ayselmsyv/Manext)
---

### MediLife AI — AI-Powered Medication Management
Hackathon MVP · Python, FastAPI, JavaScript, Google Gemini, SQLite, Render

* **Problem:** Patients, especially elderly people and those with chronic conditions, often forget doses, struggle with complex schedules, and run out of medication unexpectedly.
* **Solution:** Built an AI-powered platform around **Şəfa**, an Azerbaijani-language assistant that manages medication routines through voice, text, and image (Ask it → Scan it → Track it).
* **Architecture:** FastAPI backend with a vanilla HTML/CSS/JavaScript frontend. Gemini handles multimodal AI, with Mini RAG for context and function calling to trigger backend actions such as intake confirmation and inventory queries.
* **Key features:** Azerbaijani voice assistant, smart medication calendar, inventory monitoring, AI medication scanner (multimodal OCR), smart reminders, and simulated pharmacy and Auto-Pay workflows.
* **Responsible AI:** AI does not diagnose or prescribe; extracted medication data requires user verification; pharmacy and payment flows are simulated in the MVP.
* **Repository:** [ayselmsyv/MediLife](https://github.com/ayselmsyv/MediLife)
---

### Web-based Appointment Booking System
*ASP.NET Core Web API · SQL Server · SignalR*

- Full-stack appointment management platform with separate **Client, Provider, and Admin** panels.
- Implemented JWT authentication with refresh tokens, email two-factor authentication (2FA),
  SignalR real-time notifications, and role-based authorization.
- Core features: appointment scheduling, real-time availability slots, multi-step booking workflow,
  and automated email reminders.
- Additional modules: social feed (posts, likes, comments, follows) and an admin-managed hero slider.
- Repository: [fatimalikova/AppointmentAPP](https://github.com/fatimalikova/FinalProject)

```mermaid
flowchart TD
    C["Client Panel"] --> API["ASP.NET Core Web API"]
    P["Provider Panel"] --> API
    AD["Admin Panel"] --> API
    API --> AUTH["JWT + Refresh Tokens<br/>Email 2FA · Role-Based Authorization"]
    API --> RT["SignalR<br/>Real-Time Notifications"]
    API --> DB["SQL Server<br/>EF Core"]
```

---
### ROOT — Smart Agrotourism Platform
*“Farm2Tour” Hackathon Project · 2026*

- Smart agrotourism platform concept connecting farmers with tourists.
- Contributed to UX flow design, market research, and pitch deck preparation.
- Designed and presented an MVP with the team during a 36-hour hackathon sprint.
- Repository: [SafaroovRafiq/root_app](https://github.com/SafaroovRafiq/root_app)
---

## Contact

- LinkedIn: https://www.linkedin.com/in/fatima-malikova-b00483378
- Email: fatiamalikova@gmail.com
