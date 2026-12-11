<div align="center">

# 👋 Hi, I’m Yuesong (Anakin) Huang

**Computer Scientist · Researcher · Software Developer**

*Curious about how things work. Happiest when I can make them work a little better.*

M.S. & B.S. in Computer Science · University of Rochester

[🧬 Research](#research) · [📚 Education](#education) · [💻 Projects](#projects) · [🎮 My mods](#qol-collection) · [📧 Say hello](mailto:yhu116@u.rochester.edu)

</div>

---

## 💡 A little about me

I’m a computer scientist and researcher interested in how machine learning and foundation models can help us understand complex systems — from disease‐associated brain cell states to creative AI.

I enjoy building things that actually run: reproducible research pipelines, useful software and small systems with thoughtful interfaces. My interests span single‐cell genomics, machine learning, distributed systems and multimodal generative AI.

<a id="research"></a>

## 🧬 Research

**Research Assistant · University of Rochester Medical Center**  
*Training Generative AI to Identify Disease-Associated Cell States*  
May 2025 – Present

My research focuses on adapting single‐cell foundation models to brain transcriptomic data and understanding cell states associated with psychiatric and neurodegenerative disease.

- **Data and reproducible pipelines:** Build end‐to‐end workflows for brain snRNA-seq, including QC, normalization, highly variable gene selection, batch correction and metadata harmonization.
- **Reference mapping and annotation:** Apply scGPT‐based reference mapping and cell‐type annotation; generate and analyze latent embeddings using Scanpy and PyTorch on NAIRR GPU clusters with Slurm.
- **Foundation model adaptation:** Fine‐tune scGPT and Geneformer for cell‐type and state classification; investigate disease trajectories through controlled ablations, baselines, UMAP visualizations and model cards.

I’m particularly interested in efficient model adaptation, including selective freezing, layer‐wise learning rates and mixture‐of‐experts approaches, as well as reproducible GPU training workflows.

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
- Dean’s List every semester; A’s in all CS and mathematics major courses.

<a id="projects"></a>

## 💻 Selected projects

### [Milo Music · AI‐powered music creation](https://github.com/futurespyhi/MiloMusic)

A collaborative, end‐to‐end multimodal music‐generation platform, from spoken ideas to lyrics and music.

- Integrates Whisper, Llama-4-Scout, Gemini Flash 2.0 and YuE for speech recognition, lyric creation and full music synthesis.
- Provides a Gradio interface, model adapters and quantized deployment across different GPUs.
- Benchmarks generation latency and coordinates the multi‐model pipeline.

### [DAYS DVCS · Distributed version control in Rust](https://github.com/AnakinHuang/days_distributed_version_control_system)

A Git‐inspired version control system built to explore the design of reliable distributed software.

- Implements commits, branching, merging and remote synchronization.
- Uses information hiding and minimal interfaces around the core `FileLog` module.

### [Body Signals Analysis of Smoking and Drinking](https://github.com/AnakinHuang/body-signals-analysis-of-smoking-and-drinking)

A statistical and machine learning study of lifestyle‐related physiological patterns.

- Analyzes 70,000+ physiological samples using dimensionality reduction and predictive models.
- Uses PCA, SVM and XGBoost, achieving approximately 81% classification accuracy in the project experiments.

### [Kaggle Tweet Classifier](https://github.com/AnakinHuang/kaggle-project-classification-of-tweets-from-northern-europe)

An NLP project classifying political tweets from seven Northern European countries, with a feature‐extraction pipeline and LinearSVC achieving 77% accuracy.

## 💼 Earlier experience

**Research Participant · Department of Mathematics, University of Rochester**  
Jul 2023 – Aug 2023

Studied fractal-based metrics for retail time-series forecasting. Computed Discrete-S Energy as an approximation of Hausdorff dimension and compared it with forecastability, compression-based complexity, and forecast errors from Holt-Winters, Prophet and LSTM.

**Teaching Assistant · University of Rochester**  
Sep 2022 – Dec 2023

Supported Computer Organization and Mobile App Development through office hours, assignment and exam grading, and individual student guidance.

**Computer Science Intern & Web Group Leader · VISION X LLC**  
San Jose, CA · Aug 2020 – Oct 2020

Led a small web development team, worked on chatbot and subscription features, and optimized backend infrastructure using Django and AWS. Received a CEO recommendation for leadership and problem-solving.

<details>
<summary>🛠️ Technical background</summary>

- **Programming:** Python, Java, C, C++, C#, Rust, OCaml, Swift, JavaScript, HTML and CSS.
- **Data and statistics:** R, Stan, MATLAB, MySQL, PHP and Ruby.
- **Machine learning:** PyTorch, TensorFlow, scikit-learn, Hugging Face Transformers and Scanpy.
- **Systems and tooling:** Linux, Git, SSH, Docker, Slurm, cloud platforms (AWS, GCP), Google Colab, JMeter, AMP and common development environments.

</details>

<a id="qol-collection"></a>

## 🎮 Beyond research — Terraria modding

### 🧩 Anakin’s QoL Collection · Anakin的自制模组合集

<div align="center">

<a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3850056975"><img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/collection/background/background.png" width="620" alt="Anakin's QoL Collection artwork / Anakin的自制模组合集"></a>

**Your game. Your control. · 你的游戏，由你掌控。**

*Five independent quality-of-life mods. One consistent experience.*  
*五个独立的体验优化模组，一套统一的游玩体验。*

[🎮 Steam Workshop Collection · 创意工坊合集](https://steamcommunity.com/sharedfiles/filedetails/?id=3850056975)

</div>

Terraria modding is a personal hobby. What started as a small fix for my own playthrough grew into a collection of five open‐source mods. Each works independently, with optional integrations, native-style interfaces and English · Simplified Chinese support. The goal is simple: more control, less interruption.

- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/movement_speed_limiter/icon_small.png" width="30" height="30" alt="Movement Speed Limiter icon"> **[Movement Speed Limiter](https://github.com/AnakinHuang/MovementSpeedLimiter)** · 移动速度限制器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3849511589)
  - Make movement feel right again, without giving up the equipment you earned.
- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/live_mod_config/icon_small.png" width="30" height="30" alt="Live Mod Config icon"> **[Live Mod Config](https://github.com/AnakinHuang/LiveModConfig)** · 模组实时配置器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3850561384)
  - Fine‐tune supported mod settings while the world keeps running.
- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/opacity_transparency_controller/icon_small.png" width="30" height="30" alt="Opacity &amp; Transparency Controller icon"> **[Opacity & Transparency Controller](https://github.com/AnakinHuang/OpacityTransparencyController)** · 透明度控制器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3850014669)
  - Keep what matters visible and turn down the visual clutter.
- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/equipment_vanity_switch/icon_small.png" width="30" height="30" alt="Equipment &amp; Vanity Switch icon"> **[Equipment & Vanity Switch](https://github.com/AnakinHuang/EquipmentVanitySwitch)** · 装备与时装切换器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854015368)
  - More freedom over equipment appearance, with optional gameplay controls.
- <img src="https://raw.githubusercontent.com/AnakinHuang/MovementSpeedLimiter/v4.2.0/docs/assets/summon_buff_manager/icon_small.png" width="30" height="30" alt="Summon &amp; Buff Manager icon"> **[Summon & Buff Manager](https://github.com/AnakinHuang/SummonBuffManager)** · 召唤与Buff管理器 - [🎮 Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854022157)
  - Keep summons, Buffs and the crowded HUD under control.

---

<div align="center">

**Thanks for stopping by! 🍻**

*Always happy to talk about research, games, or something interesting to build.*

[📧 Email](mailto:yhu116@u.rochester.edu) · [🧩 Explore AQoL](https://steamcommunity.com/sharedfiles/filedetails/?id=3850056975)

</div>
