<div align="center">

# 👋 Hi, I’m Yuesong (Anakin) Huang

**Computer Scientist · Researcher · Software Developer**

*I study how gene expression varies across brain cells.*

M.S. & B.S. in Computer Science · University of Rochester

[🧬 Research](#research) · [📚 Education](#education) · [💻 Projects](#projects) · [🎮 My mods](#qol-collection) · [📧 Say hello](mailto:yhu116@u.rochester.edu)

</div>

---

## 💡 A little about me

I studied computer science at the University of Rochester. These days I work with single-cell data at the University of Rochester Medical Center. I’m interested in what changes in brain cell populations can tell us about disease.

Outside that work, I’m interested in distributed systems and generative AI. I’ve worked on a version control system in Rust and helped build a tool that turns a spoken idea into a song.

<a id="research"></a>

## 🧬 Research

**Research Assistant · University of Rochester Medical Center**  
*Training Generative AI to Identify Disease-Associated Cell States*  
May 2025 – Present

I adapt single-cell foundation models to brain single-nucleus RNA sequencing (snRNA-seq) data to study cell states associated with psychiatric and neurodegenerative diseases.

- **Data preparation** · I check data quality, normalize expression values, select highly variable genes, correct for batch effects and reconcile metadata across datasets.
- **Cell annotation** · I use scGPT to map cells to a reference dataset and assign cell types. I work with Scanpy and PyTorch and run GPU jobs on NAIRR clusters using Slurm.
- **Model training** · I fine-tune scGPT and Geneformer to classify cell types and states. I compare results against baselines, run ablation studies, inspect embeddings with UMAP and document the experiments in model cards.

When I switch to a new dataset, how much of the model do I actually need to retrain? That’s one reason I’m interested in freezing selected layers, varying learning rates by layer and experimenting with mixture-of-experts models. I also work on making GPU training runs reproducible.

<a id="education"></a>

## 📚 Education

**University of Rochester · M.S. in Computer Science**  
Rochester, NY · Aug 2024 – May 2026

- Calculated GPA: 3.71/4.00
- Graduate Tuition Scholarship (50% of full‐time tuition)
- Graduate coursework in NLP, machine vision, parallel and distributed systems, databases and networks.

**University of Rochester · B.S. in Computer Science**  
Rochester, NY · Aug 2021 – Dec 2023

- GPA: 3.96/4.00
- Merit‐based Tuition Scholarship ($5,000)
- Dean’s List every semester, with A’s in all CS and mathematics courses for my major.

<a id="projects"></a>

## 💻 Selected projects

### [Milo Music · AI‐powered music creation](https://github.com/futurespyhi/MiloMusic)

In Milo Music, you describe a song out loud and hear the result. I worked on it as part of a team.

- The pipeline uses Whisper, Llama-4-Scout, Gemini 2.0 Flash and YuE for transcription, lyrics and music.
- We built the interface in Gradio and used model adapters and quantization to run the models on different GPUs.
- We also measured how long generation took across the pipeline.

### [DAYS DVCS · Distributed version control in Rust](https://github.com/AnakinHuang/days_distributed_version_control_system)

DAYS is a Git-inspired version control system written in Rust.

- It supports commits, branches, merges and syncing with a remote.
- The rest of the system accesses file history through a small interface in `FileLog`.

### [Body Signals Analysis of Smoking and Drinking](https://github.com/AnakinHuang/the_impact_on_body-signals-analysis-of-smoking-and-drinking)

I looked at how physiological measurements relate to smoking and drinking.

- I analyzed over 70,000 samples and used PCA to reduce the number of features.
- I used SVM and XGBoost models. Classification accuracy was about 81% in these experiments.

### [Kaggle Tweet Classifier](https://github.com/AnakinHuang/kaggle-project-classification-of-tweets-from-northern-europe)

I used LinearSVC to classify political tweets from seven Northern European countries. The classifier reached 77% accuracy in the project.

## 💼 Earlier experience

**Research Participant · Department of Mathematics, University of Rochester**  
Jul 2023 – Aug 2023

I studied whether fractal measures could help predict how hard retail time series are to forecast. I used Discrete-S Energy to approximate Hausdorff dimension, then compared it with forecastability, compression-based complexity and forecast errors from Holt-Winters, Prophet and LSTM models.

**Teaching Assistant · University of Rochester**  
Sep 2022 – Dec 2023

I held office hours, worked with students one-on-one and graded assignments and exams for Computer Organization and Mobile App Development.

**Computer Science Intern & Web Group Leader · VISION X LLC**  
San Jose, CA · Aug 2020 – Oct 2020

I led a small web team, worked on chatbot and subscription features, and improved the backend using Django and AWS. I received a recommendation from the CEO for leadership and problem-solving.

<details>
<summary>🛠️ Technical background</summary>

- **Programming and web development** · Python, Java, C, C++, C#, Rust, OCaml, Swift, JavaScript, PHP, Ruby, HTML and CSS.
- **Data and statistics** · R, Stan, MATLAB and MySQL.
- **Machine learning** · PyTorch, TensorFlow, scikit-learn, Hugging Face Transformers and Scanpy.
- **Systems and tools** · Linux, Git, SSH, Docker, Slurm, AWS, GCP, Google Colab, JMeter and AMP.

</details>

<a id="qol-collection"></a>

## 🎮 Beyond research — Terraria modding

### 🧩 Anakin’s QoL Collection · Anakin的自制模组合集

<div align="center">

<a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3850056975"><img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/collection/background/background.png" width="620" alt="Anakin's QoL Collection artwork / Anakin的自制模组合集"></a>

**Your game. Your control. · 你的游戏，由你掌控。**

*Five standalone Terraria mods. Pick the ones you want.*<br>
*五个模组都能单独用，挑喜欢的装就好。*

[🎮 Steam Workshop Collection · 创意工坊合集](https://steamcommunity.com/sharedfiles/filedetails/?id=3850056975)

</div>

I got into Terraria modding during a Calamity playthrough. By late game, I was moving so fast that a small dodge could send me halfway across the arena. I liked my gear. I just wanted to slow down a little. That’s how Movement Speed Limiter started. I’ve made four more mods since then. All five are open source and available in English and Simplified Chinese.

- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/movement_speed_limiter/icon_small.png" width="30" height="30" alt="Movement Speed Limiter icon"> **[Movement Speed Limiter](https://github.com/AnakinHuang/MovementSpeedLimiter)** · 移动速度限制器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3849511589)
  - Adjust how fast you run, jump and fly while keeping your gear.
- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/live_mod_config/icon_small.png" width="30" height="30" alt="Live Mod Config icon"> **[Live Mod Config](https://github.com/AnakinHuang/LiveModConfig)** · 模组实时配置器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3850561384)
  - Find and change mod settings while you play.
- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/opacity_transparency_controller/icon_small.png" width="30" height="30" alt="Opacity &amp; Transparency Controller icon"> **[Opacity & Transparency Controller](https://github.com/AnakinHuang/OpacityTransparencyController)** · 透明度控制器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3850014669)
  - Fade your minions and projectiles so you can see the boss.
- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/equipment_vanity_switch/icon_small.png" width="30" height="30" alt="Equipment &amp; Vanity Switch icon"> **[Equipment & Vanity Switch](https://github.com/AnakinHuang/EquipmentVanitySwitch)** · 装备与时装切换器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854015368)
  - Hide individual pieces of armor or let vanity items grant bonuses.
- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/summon_buff_manager/icon_small.png" width="30" height="30" alt="Summon &amp; Buff Manager icon"> **[Summon & Buff Manager](https://github.com/AnakinHuang/SummonBuffManager)** · 召唤与Buff管理器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854022157)
  - Set the order in which minions are dismissed and group buffs on your screen.

---

<div align="center">

**Thanks for stopping by! 🍻**

*Feel free to email me about research, games or a project you’re working on.*

[📧 Email](mailto:yhu116@u.rochester.edu) · [🧩 Explore AQoL](https://steamcommunity.com/sharedfiles/filedetails/?id=3850056975)

</div>
