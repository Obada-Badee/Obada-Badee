<h1 align="center">Hi, I'm Obada 👋</h1>

<h3 align="center">AI & Robotics Researcher · Platform Engineer at Enigma AI</h3>

<p align="center">
  <a href="https://obada.obdevapps.com/">
    <img src="https://img.shields.io/badge/Website-0B4C9C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/>
  </a>
  <a href="https://scholar.google.com/citations?hl=en&user=3CyNTeEAAAAJ">
    <img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar"/>
  </a>
  <a href="https://arxiv.org/abs/2603.25467">
    <img src="https://img.shields.io/badge/arXiv-GridVAD-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv"/>
  </a>
  <a href="https://www.linkedin.com/in/obada-badee/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:obadabadee.pro@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

---

### 🚀 About Me

I'm an **Electrical & Electronic Engineer** (First Class Honours, University of Khartoum) and AI researcher working on **robots that can be trusted to plan and act on their own**: LLM-driven task planning, Vision-Language Models, and robot execution that is checked against the world rather than taken on the planner's word.

- 🦾 **[LATCH](https://github.com/Obada-Badee/latch-manipulation)**: my language-driven Franka Panda manipulation system in ROS 2, evaluated over 625 trials scored against simulator ground truth.
- 📄 **[GridVAD](https://arxiv.org/abs/2603.25467)**: training-free open-set video anomaly detection, accepted at the LSVOS Workshop, ECCV 2026.
- 🎯 **Research interest**: self-sufficient embodied AI, with compact planners that run onboard the robot and verify every action they take.

🔭 Currently a **Platform Engineer at Enigma AI**, owning an AI-powered customer communication platform in production.
🧪 Previously a **Research Assistant** at the Institute of Space Research & Aerospace and a **Teaching Assistant** in Sampled Data & Optimal Control at the University of Khartoum.
📱 On the side, I ship Flutter apps: **[Plan It](https://play.google.com/store/apps/details?id=com.obdev.plan_it)** and **[Montra](https://play.google.com/store/apps/details?id=com.obdev.montra)** are live on Google Play.
📫 Reach me at **obadabadee.pro@gmail.com**

---

### 📌 Featured Work

#### 🦾 [LATCH: Language-Anchored Task Execution with Checked Handling](https://github.com/Obada-Badee/latch-manipulation)
A Franka Panda driven by natural language in which every layer is checked against something independent: affordances are solved by the robot's own IK and collision checker, grasps are verified from joint states, and task success is read from the simulator, never from the planner's own report. Perception is a YOLOv8-OBB detector trained on synthetic data rendered through the deployed Gazebo camera pipeline. Across 625 scored trials, real success stayed at 53–63% in every condition while the agent's self-reported success ran above it, by up to 26 points. All trial data is released with the code; the paper is in preparation.
`ROS 2 Jazzy` `MoveIt 2` `Gazebo` `YOLOv8-OBB` `LLM tool calling` `Python`

#### 🎥 [GridVAD: Open-Set Video Anomaly Detection](https://arxiv.org/abs/2603.25467)
LSVOS Workshop, ECCV 2026 · equal-contribution co-author. A training-free propose–ground–propagate pipeline: a VLM proposes anomalies from stratified frame grids, Self-Consistency Consolidation filters hallucinations, Grounding DINO grounds each proposal and SAM 2 propagates it as a mask. Highest Pixel-AUROC on UCSD Ped2 (77.59) among compared methods, with 2.7× fewer model calls than per-frame querying.
`Python` `PyTorch` `VLMs` `Grounding DINO` `SAM 2` · [📄 arXiv](https://arxiv.org/abs/2603.25467) · [🌐 Project Page](https://gridvad.github.io) · [💻 Code](https://github.com/Obada-Badee/GridVAD)

#### 🤖 [LLM-Based Robotic Task Planner](https://github.com/A7mdos/llm-robotics-task-planner)
Graduation project (Grade A+). An affordance-guided framework integrating LLMs with low-level robotic control: it interprets scene semantics, selects action primitives, and executes on a Franka Emika Panda arm in Webots simulation through a modular perception–reasoning–execution architecture.
`Python` `LLMs` `Webots` `MuJoCo` `Robotics`

---

### 🛠️ Tech Stack

**Robotics & Simulation**
<p>
  <img src="https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white"/>
  <img src="https://img.shields.io/badge/MoveIt_2-1F2937?style=flat-square&logoColor=white"/>
  <img src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square&logoColor=white"/>
  <img src="https://img.shields.io/badge/Webots-006699?style=flat-square&logoColor=white"/>
  <img src="https://img.shields.io/badge/MuJoCo-EF4135?style=flat-square&logoColor=white"/>
  <img src="https://img.shields.io/badge/CARLA-1F2937?style=flat-square&logoColor=white"/>
</p>

**AI / ML**
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/Ultralytics_YOLO-111F68?style=flat-square&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/LlamaIndex-7B61FF?style=flat-square&logoColor=white"/>
</p>

**Languages**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/>
</p>

**Platform, Cloud & Mobile**
<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>
  <img src="https://img.shields.io/badge/Azure_AI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white"/>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/>
  <img src="https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black"/>
</p>

---

### 🏆 Highlights

- 📄 **Published researcher**: co-author of GridVAD (LSVOS Workshop, ECCV 2026, [arXiv:2603.25467](https://arxiv.org/abs/2603.25467))
- 🎓 **First Class Honours** in Electrical & Electronic Engineering, University of Khartoum
- 💻 **IEEEXtreme 12.0**: 4th in Sudan, 388th globally
- 🌍 **Content Team Coordinator**, IndabaX Sudan: led content for the national AI conference, 15+ sessions across eight workshops
- 🎒 **ALX Africa Software Engineering Graduate**: 12-month intensive programme in systems programming, algorithms and large-scale software design

---

<p align="center"><i>"Bridging research and real-world systems — from robotic arms to mobile apps."</i></p>
