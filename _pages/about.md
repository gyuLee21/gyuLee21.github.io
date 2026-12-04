---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# 😃 About me

I'm an undergraduate student in **Military Digital Convergence** at **Ajou University**, with a minor in **Mechanical Engineering**, currently serving as an **AI Engineer** in the R.O.K. Air Force. I work on **learning-based modeling and control for aerial systems**, from Koopman operator methods for flight control to **GPU-parallel simulation and multi-agent reinforcement learning** for autonomous air combat.

# 🔥 News

- *2026.11*: 🏅 **Excellence Award** (Air Force Academy Superintendent's Award) and an oral presentation at the **Future Aerospace Conference** (co-organized by R.O.K. Air Force Academy & KAIST)
- *2026.09*: 🏆 **1st Place, Grand Prize** (Minister of Science and ICT Award) at the **2026 AI Pilot Top Gun Challenge** among 290 teams, undefeated
- *2026.07*: 🏆 **1st Place, Grand Prize** (Air Force Chief of Staff Award), AI Competition at the **8th R.O.K. Air Force Hackathon**
- *2026.03*: Published a journal paper on Koopman autoencoder-based quadrotor modeling and control in **KSAS**
- *2024.06*: Presented a poster at the **KIMST Annual Conference**

# 🔬 Research Experience

- **GPU-Parallel Simulation for Autonomous Air Combat Policy Learning** · *2026.07 - 2026.11* · Co-first author · [[Code]](https://github.com/gyuLee21/2026_AI_Pilot_Challenge-1st_Solution)
  - Implemented a batched CUDA F-16 6-DoF flight dynamics model running 4,096 parallel environments, **335.7× faster** than a 12-worker CPU baseline.
  - Designed an active league self-play framework with a bounded opponent pool and 12 exploiter agents that search for weaknesses in the main policy.
  - Reached a **93.7% win rate** over 1,100 games against 11 unseen opponent policies, and won the 2026 AI Pilot Top Gun Challenge **undefeated**.

- **Data-Driven Flight Control using Koopman Operator Theory** · *2024.03 - 2025.08* · Undergraduate researcher (Advisor: Prof. Jongho Park)
  - Proposed a Koopman autoencoder that learns linear dynamics from quadrotor flight data, enabling linear MPC tracking without an analytical model.
  - Reduced prediction error by **23–79%** (position) and **88–92%** (attitude) compared with standard EDMD, while running in real time at 100 Hz.

# 📝 Publications

**Journal Articles**

- **[J1] [Data-Driven Modeling and Control Using a Koopman Autoencoder: Application to a Quadrotor](https://doi.org/10.5139/JKSAS.2026.54.3.263)**  
  **Gyuyeon Lee**, Jongho Park* · *KSAS*, 54(3), 263–274, 2026. (In Korean)

**Conference Presentations**

- **[C2] Autonomous Air Combat Policy Learning with GPU-Parallel Flight Simulation and Active League Self-Play**  
  **Gyuyeon Lee**†, Taemin Lee†, Junhwa Shin† (†equal contribution) · *Future Aerospace Conference* (co-organized by R.O.K. Air Force Academy & KAIST), Cheongju, 2026. (Oral)

- **[C1] Analysis and Control of Aircraft Rotational Dynamics Based on Koopman Operator**  
  **Gyuyeon Lee**, Jongho Park*, Jaesung Lim · *KIMST Annual Conference*, Jeju, 2024. (Poster)

# 🎖 Honors and Awards

- *2026.11*, **Excellence Award** (Air Force Academy Superintendent's Award), Future Aerospace Conference
- *2026.09*, **1st Place, Grand Prize** (Minister of Science and ICT Award), 2026 AI Pilot Top Gun Challenge, hosted by Korea Aerospace University (290 teams)
- *2026.07*, **1st Place, Grand Prize** (Air Force Chief of Staff Award), AI Competition, 8th R.O.K. Air Force Hackathon
- *2025*, **Kim Hye-jeong Scholarship**, Korea Meteorological Administration
- *2021 - 2024*, **R.O.K. Air Force Defense IT Scholarship** (full tuition, 4 years)
- *2024*, **2nd Prize**, Internship Experience Essay Contest, Ajou University

# 📖 Education

- *2021.03 - 2027.08 (Expected)*, **B.S. in Military Digital Convergence**, Minor in Mechanical Engineering, Ajou University (GPA 4.28 / 4.5)
- *2018.03 - 2021.02*, Incheon Jinsan Science High School

# 💼 Experience

- *2025.09 - 2027.05 (Expected)*, **R.O.K. Air Force**, Intelligent Information Systems Management Group — AI Engineer, AI Acceleration Team (since 2026.04), during mandatory military service
  - Developed and deployed a RAG-based chatbot and the systems built on it, on an isolated military network.
- *2025.03 - 2025.06*, **Autonomous Robotics Research Lab**, Ajou University — Undergraduate researcher
  - Built a drone simulation environment (ROS2, PX4, AirSim) with software-in-the-loop pipelines for control testing.
- *2024.01 - 2024.02*, [Korea Aerospace Industries (KAI)](https://www.koreaaero.com/en/) — Structural Test Team intern
  - Ran structural integrity and load calibration tests for the KF-21 and the Marine Attack Helicopter.
- *2023.06 - 2023.08*, [Xperix](https://www.xperix.com/) — Algorithm Team intern
  - Built a face anti-spoofing pipeline end to end, reaching 98% test accuracy with a fine-tuned MobileNet V3.

# 🛠 Projects

- **Drone Controller Design from Scratch** · *2024.03 - 2024.06* · Self-designed credit course (Ajou Paran Semester), grade A+
  - Built a 6-DoF quadrotor simulator and designed cascaded attitude/position controllers via linearization and Bode-based tuning; tested on hardware.
- **Custom RC Biplane Design and Flight Test** · *2024.06 - 2024.08*
  - Traced takeoff stalls and in-flight flipping to canard-induced pitch instability, then redesigned the layout to achieve stable flight.
- **Drive-by Sinkhole Anomaly Detection** · *2025.03 - 2025.06*
  - Built an RC-car vibration testbed and an unsupervised autoencoder detector reaching 0.99 AUC on highly imbalanced data.

# 🧑‍🏫 Teaching Assistant

- **Object-Oriented Programming** — 2024 Fall
- **Automatic Control** — 2024 Spring
- **Discrete Mathematics** — 2022 Spring
