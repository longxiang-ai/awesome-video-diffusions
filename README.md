# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-video-diffusions/)**: an interactive paper map, monthly trends, topic network, co-author network and author rankings of every tracked paper.

> Last Update: 2026-11-30 06:31:58

## 📰 Latest Updates

🗺️ **[2026-09-30] Paper Atlas on GitHub Pages**
- New [interactive site](https://longxiang-ai.github.io/awesome-video-diffusions/) built from all daily snapshots, rebuilt after every update

🔧 **[2026-08-08] Resilient Scheduled Updates**
- Temporary arXiv rate limits, server errors, and timeouts now preserve the latest valid data and finish with a warning
- Added stable search exit codes, atomic publication, strict JSON validation, and fallback to any valid historical snapshot

🔎 **[2026-08-08] Broader and More Accurate Video Indexing**
- Expanded coverage to 1,000 relevant papers across diffusion, flow matching, autoregressive generation, world models, editing, enhancement, and audio-video generation
- Added broader arXiv domains, local relevance filtering, and boundary-aware category matching for acronyms such as DiT, T2V, I2V, and V2V

🚀 **[2026-02] Project Launched — v1.0**
- Adapted from [awesome-gaussians](https://github.com/longxiang-ai/awesome-gaussians) framework for tracking video diffusion research
- **Unified CLI**: Single entry point `python main.py` with subcommands: `init`, `search`, `suggest`, `export-bib`, `readme`
- **Interactive Configuration Wizard**: Run `python main.py init` to set up keywords, domains, time range, and API keys step-by-step
- **Custom Time Range Filtering**: Support relative periods (`6m`, `1y`, `2y`) and absolute date ranges
- **Smart Link Extraction**: Automatically extracts and classifies GitHub, project page, dataset, video, demo, and HuggingFace links from paper abstracts
- **BibTeX Export**: Fetch BibTeX from arXiv and export to `.bib` files with category/date filters
- **LLM Keyword Suggestion**: Paste a few paper titles or arXiv IDs, and an LLM automatically generates optimized search keywords
- **arXiv Domain Filtering**: Restrict searches to specific arXiv categories (e.g., `cs.CV`, `cs.AI`, `cs.MM`)
- **16 Research Categories**: Comprehensive taxonomy covering T2V, I2V, video editing, controllable generation, world models, and more

- View detailed updates: [News.md](News.md) 📋

---

## Categories

- [3D-aware Video Generation](#3d-aware-video-generation) (53 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (189 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (382 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (50 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (327 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (45 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (75 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (238 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (134 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (275 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (319 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (116 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (86 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (23 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (176 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (245 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

*Showing the latest 50 out of 53 papers*

- **[Let It Glow: Controllable Emissification of Non-Emissive Textured 3D Assets with Video Diffusion Priors](https://arxiv.org/abs/2611.37798v1)**  
  Authors: Zhiyuan Zhang, Linjun Li, Zijian Zhou, Haobo Yuan, Tiancheng Shen, Long Chen, Yichen Gong, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37798v1.pdf)  
  Keywords: controllable, diffusion model, image to video, image-to-video, video diffusion, view-consistent  
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v1)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v1.pdf)  
  Keywords: dynamics, multi-view video, multi-view video generation, physics, simulation, trajectory, video generation  
- **[EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data](https://arxiv.org/abs/2611.35934v1)**  
  Authors: Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35934v1.pdf)  
  Keywords: multi-view video, multi-view video generation, physical, robot learning, video generation  
- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: camera control, camera motion, controllable, interactive, novel view, physical, video generation, video world model, view-consistent, world model  
- **[GeoMVGen: Joint Appearance-Geometry Modeling for Multi-View Video Generation in Robotic Manipulation](https://arxiv.org/abs/2611.31689v1)**  
  Authors: Qiaoqiao Jia, Guile Wu, Dongfeng Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31689v1.pdf)  
  Keywords: controllable, diffusion transformer, multi-view video, multi-view video generation, video diffusion, video diffusion transformer, video generation  
- **[VG3R: Video Generation Model for Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2611.28520v2)**  
  Authors: Jingong Chen, Qingwen Zhang, Linlian Jiang, Xinxin Zuo, Yang Wang, Chulwoo Pack, Kyle Gao, Patric Jensfelt, Kwanghee Won  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28520v2.pdf) | [![GitHub](https://img.shields.io/github/stars/KTH-RPL/VG3R?style=social)](https://github.com/KTH-RPL/VG3R)  
  Keywords: camera motion, denoising, novel view, video generation  
- **[SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video](https://arxiv.org/abs/2611.25340v1)**  
  Authors: Bowen Xue, Saeed Hadadan, Fabrice Rousselle, Zahra Montazeri, Ravi Ramamoorthi, Milos Hasan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25340v1.pdf)  
  Keywords: layout, novel view, video generation  
- **[WaveView: The Novel View Is in the Noise](https://arxiv.org/abs/2611.23994v1)**  
  Authors: Kaiwen Wang, Jan-Hendrik Pauls, Yinzhe Shen, Frank Bieder, Christoph Stiller  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23994v1.pdf)  
  Keywords: architecture, benchmark, diffusion model, layout, novel view, video diffusion  
- **[FastFrames: Video Generation at Interactive Latency](https://arxiv.org/abs/2611.23226v2)**  
  Authors: Gene Chou, Guandao Yang, Fujun Luan, Lars Mescheder, Wei Dong, Stephan Richter, Vladlen Koltun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23226v2.pdf)  
  Keywords: autoregressive, autoregressive video, camera-conditioned, interactive, physics, video diffusion, video generation  
- **[JVT: Just Video Transformer makes pixel-space video diffusion simple](https://arxiv.org/abs/2611.18549v1)**  
  Authors: Jianjun Zhou, Hua Geng, Haoyu Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18549v1.pdf)  
  Keywords: camera-conditioned, dit, style, video diffusion  

### Applications

*Showing the latest 50 out of 189 papers*

- **[FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049v1)**  
  Authors: Ziyuan Zhao, Yuxuan Wu, Gus Xia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37049v1.pdf)  
  Keywords: architecture, benchmark, efficient, game, interactive, simulation, style, video generation  
- **[Continuo: Ledger-Based Planning and Request-Space Evaluation for Ultra-Long-Form Video Generation](https://arxiv.org/abs/2611.37030v1)**  
  Authors: Ritwik Reddy Munagala, Sai Krishna Mendu, Mahesh KMB  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37030v1.pdf)  
  Keywords: evaluation, film, long-form, long-form video, video generation  
- **[Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning](https://arxiv.org/abs/2611.36916v1)**  
  Authors: Yanzhe Hu, Xiang Li, Yuzheng Zhang, Qiuyue Li, Zhijie Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36916v1.pdf)  
  Keywords: dynamics, embodied, image to video, image-to-video, physical, physical consistency, physics, physics-aware, video generation  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: autonomous driving, benchmark, controllable, diffusion transformer, distillation, driving, dynamics, layout, physical, trajectory, video world model, world model  
- **[EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data](https://arxiv.org/abs/2611.35934v1)**  
  Authors: Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35934v1.pdf)  
  Keywords: multi-view video, multi-view video generation, physical, robot learning, video generation  
- **[MaLiang: Painting Playable Game Worlds from Numbers](https://arxiv.org/abs/2611.35782v1)**  
  Authors: Zhiyang Deng, Shushan Xu, Yeying Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35782v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YeyingLab/MaLiang?style=social)](https://github.com/YeyingLab/MaLiang) | [![Project](https://img.shields.io/badge/-Project-blue)](https://yeyinglab.github.io/MaLiang)  
  Keywords: diffusion transformer, game, layout, video autoencoder, video diffusion, video diffusion transformer, video generation  
- **[FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning](https://arxiv.org/abs/2611.35735v1)**  
  Authors: Zhiyang Guo, Yanni Zhang, Hanlei Guo, Haolin Lu, Alan Zhao, Ran Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35735v1.pdf)  
  Keywords: driving, interactive, video generation  
- **[SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice](https://arxiv.org/abs/2611.35609v1)**  
  Authors: Yu Liu, Jialiang Zhang, Haitao Lin, Ziyi Cai, Yanqi Bao, Zhitong Huang, He Zhang, Shuo Wang, Zipei Fan, Jingbo Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35609v1.pdf)  
  Keywords: diffusion transformer, embodied, video diffusion, video diffusion transformer, world model  
- **[EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving](https://arxiv.org/abs/2611.35159v1)**  
  Authors: Philip Jacobson, Xin Ye, Jiaming Liu, Sungheon Park, Xinyue Wang, Zhen Li, Yimeng Zhang, Burhan Yaman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35159v1.pdf)  
  Keywords: architecture, autonomous driving, driving, evaluation, text to video, text-to-video, trajectory  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: embodied, physical, video generation, video prediction, world model  

### Architecture & Efficiency

*Showing the latest 50 out of 382 papers*

- **[SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](https://arxiv.org/abs/2611.37711v1)**  
  Authors: Junsong Chen, Shuchen Xue, Yitong Li, Jincheng Yu, Haopeng Li, Haozhe Liu, Jingyu Xin, Daquan Zhou, Ping Luo, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37711v1.pdf)  
  Keywords: audio-video generation, distillation, efficient, sound, video generation  
- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: benchmark, diffusion transformer, evaluation, identity, video diffusion, video diffusion transformer, video editing  
- **[Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference](https://arxiv.org/abs/2611.37574v1)**  
  Authors: Wenxiao Wu, Yukang Feng, Yachen Gao, Chengming Xu, Moran Li, Jingyu Li, Ming Xie, Xiaobin Hu, Xinwei Sun, Jing-Hao Xue, Nong Sang, Yanwei Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37574v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Wu-Wenxiao/CCache?style=social)](https://github.com/Wu-Wenxiao/CCache)  
  Keywords: acceleration, denoising, dynamics, video generation, video synthesis  
- **[Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation](https://arxiv.org/abs/2611.37173v1)**  
  Authors: Ji Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37173v1.pdf)  
  Keywords: flow matching, video diffusion, video prediction  
- **[FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049v1)**  
  Authors: Ziyuan Zhao, Yuxuan Wu, Gus Xia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37049v1.pdf)  
  Keywords: architecture, benchmark, efficient, game, interactive, simulation, style, video generation  
- **[SAGA: A Surgical Agentic Generation Architecture for Perception-in-the-Loop Controllable Video Generation](https://arxiv.org/abs/2611.37029v1)**  
  Authors: Qirui Zhong, Juncheng Wang, Shujun Wang, Cheng Xue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37029v1.pdf)  
  Keywords: architecture, benchmark, controllable, evaluation, trajectory, video generation, video synthesis  
- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: distillation, dit, dynamics, video generation  
- **[InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing](https://arxiv.org/abs/2611.36998v1)**  
  Authors: Zhengtong Zhu, Wenjie Dong, Zhi Xu, He Wang, Yudong Zhu, Xin Ouyang, Chen Zhu, Jiaqing Fan, Liwei Qian, Xin Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36998v1.pdf)  
  Keywords: benchmark, efficient, instruction-guided, video editing  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: autonomous driving, benchmark, controllable, diffusion transformer, distillation, driving, dynamics, layout, physical, trajectory, video world model, world model  
- **[TriDiT: Accelerating Video Editing via Dynamic Source Token Compression](https://arxiv.org/abs/2611.35927v1)**  
  Authors: Han Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35927v1.pdf)  
  Keywords: denoising, dit, efficient, layout, sparse attention, video editing  

### Audio & Multi-modal

- **[SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](https://arxiv.org/abs/2611.37711v1)**  
  Authors: Junsong Chen, Shuchen Xue, Yitong Li, Jincheng Yu, Haopeng Li, Haozhe Liu, Jingyu Xin, Daquan Zhou, Ping Luo, Song Han, Enze Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37711v1.pdf)  
  Keywords: audio-video generation, distillation, efficient, sound, video generation  
- **[ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment](https://arxiv.org/abs/2611.37688v1)**  
  Authors: Hamza Farach, Renaud Vandeghen, Fida Mohammad Thoker, Bernard Ghanem, Anthony Cioppa  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37688v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uliege-viulab.github.io/vifclip)  
  Keywords: multi-modal, text to video, text-to-video  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: audio-driven, avatar, denoising, distillation, interactive, simulation, streaming, talking head, video diffusion  
- **[Search or Scoring? Diagnosing Why Visual World-Model Planners Fail](https://arxiv.org/abs/2611.25347v1)**  
  Authors: Haoxuan Jia, Yang Liu, Shang Luo, Chenhao Wu, Zixiang Ni, Yingguang Yang, Feng Zhang, Chongyang Zhang, Hao Zheng, Kefu Xu, Congjing Ran, Jifeng Zhu, Bin Chong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25347v1.pdf)  
  Keywords: sound, visual world model, world model  
- **[Beyond Co-Generation: Rethinking Jointness in Joint Audio-Video Generation](https://arxiv.org/abs/2611.22857v1)**  
  Authors: Jihoo Jung, Ji-Hoon Kim, Suyeon Lee, Gia Thinh Pham, Joon Son Chung  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22857v1.pdf)  
  Keywords: audio-video generation, benchmark, joint audio-video, video generation  
- **[Découpage: Directorial Audio-Visual Control for Long Multi-Shot Video Generation](https://arxiv.org/abs/2611.18866v1)**  
  Authors: Yifan Wang, Hao Ouyang, Qiuyu Wang, Yihao Meng, Wen Wang, Zeyue Tian, Yichong Lu, Hanlin Wang, Qingyan Bai, Zichen Liu, Yujun Shen, Qifeng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18866v1.pdf)  
  Keywords: audio-video generation, cinematic, diffusion model, driving, dynamics, joint audio-video, long-form, sound, video diffusion, video generation  
- **[LongCat-Video-Avatar 1.6 Technical Report](https://arxiv.org/abs/2611.18822v2)**  
  Authors: Meituan LongCat Team, Xunliang Cai, Yiqi Chen, Feng Gao, Xiaoyu Kong, Le Li, Hongyu Liu, Xiaoming Wei, Tianyu Yang, Yong Zhang, Sijie Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18822v2.pdf)  
  Keywords: audio-driven, audio-driven avatar, avatar, distillation, long video, temporal consistency, video generation  
- **[TaoMate-HD: Progressive-Resolution Autoregressive Audio-Video Generation](https://arxiv.org/abs/2611.03394v1)**  
  Authors: Qijun Gan, Chenwei Zhang, Xinyang Li, Meiguang Jin, Junfeng Ma, Shen Qiu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.03394v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://taoliveaigc.github.io/TaoMate-HD)  
  Keywords: audio-video generation, autoregressive, denoising, distillation, streaming, trajectory, video generation  
- **[OmniOPD: Stable On-Policy Distillation for Joint Audio-Video Generation](https://arxiv.org/abs/2611.02803v1)**  
  Authors: Zihao Fan, Xin Lu, Jie Huang, Hexin Zhang, Xueyang Fu, Zheng-Jun Zha  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.02803v1.pdf)  
  Keywords: audio-video generation, distillation, joint audio-video, video generation  
- **[CAST-Bench: Tracing Every Sound to Its Source in Multi-Shot Audio-Video Generation](https://arxiv.org/abs/2611.05422v1)**  
  Authors: Yucong Liu, Qi Tian, Shuyuan Tu, Kaihang Pan, Weijie Kong, Chao Pan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.05422v1.pdf) | [![GitHub](https://img.shields.io/github/stars/yucong-liu/CAST-Bench-public?style=social)](https://github.com/yucong-liu/CAST-Bench-public)  
  Keywords: audio-video generation, benchmark, evaluation, identity, sound, video generation  

### Controllable Generation

*Showing the latest 50 out of 327 papers*

- **[Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932v1)**  
  Authors: Yihang Luo, Zunnan Xu, Shangchen Zhou, Yushi Lan, Kang Liao, Zerui Gong, Xiao-Ming Wu, Qingyi Tao, Zhonghua Wu, Bixuan Jin, Fei Wang, Zhi Hou, Xiaogang Wang, Xingang Pan, Chen Change Loy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37932v1.pdf)  
  Keywords: controllable, layout, physical, physical simulation, simulation, video generation, world model  
- **[Edit the Shoot, Not the Shot: Aesthetic Portrait Reshooting with Video Action Simulators](https://arxiv.org/abs/2611.37825v1)**  
  Authors: Shen Ou-Yang, Dong Chen, Xianhui Lin, Xiaoming Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37825v1.pdf)  
  Keywords: benchmark, camera control, diffusion model, video diffusion  
- **[Let It Glow: Controllable Emissification of Non-Emissive Textured 3D Assets with Video Diffusion Priors](https://arxiv.org/abs/2611.37798v1)**  
  Authors: Zhiyuan Zhang, Linjun Li, Zijian Zhou, Haobo Yuan, Tiancheng Shen, Long Chen, Yichen Gong, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37798v1.pdf)  
  Keywords: controllable, diffusion model, image to video, image-to-video, video diffusion, view-consistent  
- **[Scene-Graph Steering for Video Diffusion Models](https://arxiv.org/abs/2611.37241v1)**  
  Authors: Leonardo Stoppani, Donald Shenaj, Davide Bacciu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37241v1.pdf)  
  Keywords: layout, t2v, text to video, text-to-video, video diffusion, video generation  
- **[SAGA: A Surgical Agentic Generation Architecture for Perception-in-the-Loop Controllable Video Generation](https://arxiv.org/abs/2611.37029v1)**  
  Authors: Qirui Zhong, Juncheng Wang, Shujun Wang, Cheng Xue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37029v1.pdf)  
  Keywords: architecture, benchmark, controllable, evaluation, trajectory, video generation, video synthesis  
- **[Revisit with Evidence: Agentic Video Generation with Spatial Memory](https://arxiv.org/abs/2611.37026v1)**  
  Authors: Qirui Zhong, Juncheng Wang, Shujun Wang, Cheng Xue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37026v1.pdf)  
  Keywords: trajectory, video generation  
- **[InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing](https://arxiv.org/abs/2611.36998v1)**  
  Authors: Zhengtong Zhu, Wenjie Dong, Zhi Xu, He Wang, Yudong Zhu, Xin Ouyang, Chen Zhu, Jiaqing Fan, Liwei Qian, Xin Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36998v1.pdf)  
  Keywords: benchmark, efficient, instruction-guided, video editing  
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v1)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v1.pdf)  
  Keywords: dynamics, multi-view video, multi-view video generation, physics, simulation, trajectory, video generation  
- **[ChangeWAM: Bidirectional Change Guidance for World-Action Models](https://arxiv.org/abs/2611.36356v1)**  
  Authors: Hanxue Zhang, Baole Fang, Yating Wang, Mulin Yu, Tao Lu, Junting Dong, Chunhua Shen, Qingsong Yao, Haoyu Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36356v1.pdf)  
  Keywords: action-conditioned, video generation, video prediction  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: autonomous driving, benchmark, controllable, diffusion transformer, distillation, driving, dynamics, layout, physical, trajectory, video world model, world model  

### Human & Character Animation

- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: autoregressive, avatar, controllable, distillation, dynamics, motion control, portrait animation, streaming, video diffusion  
- **[DualCast: Dual-Image Conditioned Diffusion Transformers for Digital Human E-Commerce Video Generation](https://arxiv.org/abs/2611.33734v1)**  
  Authors: Lifan Jiang, Yifan Huang, Jixuan Zhang, Peifeng Wang, Yuying Ma, Dehai Zhao, Deng Cai, Boxi Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33734v1.pdf)  
  Keywords: camera control, camera trajectory, digital human, evaluation, game, trajectory, video generation  
- **[CoSMo: A Compact Spectral Space of Body Motion in Video](https://arxiv.org/abs/2611.33296v1)**  
  Authors: Maham Tanveer, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33296v1.pdf)  
  Keywords: body motion, image to video, image-to-video, motion transfer  
- **[AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1)**  
  Authors: Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson, Patrick Pérez  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26540v1.pdf)  
  Keywords: audio-driven, avatar, denoising, distillation, interactive, simulation, streaming, talking head, video diffusion  
- **[VisualTalk-Bench: Evaluating Question-Driven Avatar-Led Video Explanations](https://arxiv.org/abs/2611.25444v1)**  
  Authors: Xin Zhang, Tujie Xu, Zhiyi Chen, Xiaodong Zhang, Sicheng Yang, Minglei Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25444v1.pdf)  
  Keywords: avatar, education, evaluation, video generation  
- **[MAVE: Reconstructing Editable 3D Blockouts from Film Shots](https://arxiv.org/abs/2611.22464v2)**  
  Authors: Yifan Chang, Jian Yang, Jiangnan Shao, Xiaofeng Wang, Zhaoxin Fan, Renjing Xu, Ming Lu, Xingang Wang, Zheng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22464v2.pdf) | [![GitHub](https://img.shields.io/github/stars/yfChang-cv/MAVE?style=social)](https://github.com/yfChang-cv/MAVE)  
  Keywords: benchmark, camera motion, film, human motion, layout, video generation  
- **[PromptPoseFX: Authoring Pose-Driven Visual Effects through Augmented Prompting and Interactive Refinement](https://arxiv.org/abs/2611.20485v1)**  
  Authors: Kexin Zheng, Hui Ye, Hongbo Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.20485v1.pdf)  
  Keywords: human motion, interactive, video editing  
- **[LongCat-Video-Avatar 1.6 Technical Report](https://arxiv.org/abs/2611.18822v2)**  
  Authors: Meituan LongCat Team, Xunliang Cai, Yiqi Chen, Feng Gao, Xiaoyu Kong, Le Li, Hongyu Liu, Xiaoming Wei, Tianyu Yang, Yong Zhang, Sijie Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18822v2.pdf)  
  Keywords: audio-driven, audio-driven avatar, avatar, distillation, long video, temporal consistency, video generation  
- **[Few-Step Streaming Video Generation via Condition Shifting](https://arxiv.org/abs/2611.14033v1)**  
  Authors: Deyuan Liu, Jungang Li, Kaiwen Zheng, Kai Jiang, Jintao Chen, Yaole Wang, Ming Lin, Tao Lin, Jianfei Chen, Jun Zhu, Jintao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.14033v1.pdf)  
  Keywords: avatar, distillation, streaming, streaming video generation, video generation  
- **[Emo-LiveSync: Real-Time Universal Lip Synchronization with Explicit Emotion Control](https://arxiv.org/abs/2611.09074v1)**  
  Authors: Sangjoon Yu, Seungeun Lee, JoonHeyok Shin, Ji-Su Kang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.09074v1.pdf)  
  Keywords: efficient, film, portrait animation, video generation  

### Image-to-Video Generation

*Showing the latest 50 out of 75 papers*

- **[Let It Glow: Controllable Emissification of Non-Emissive Textured 3D Assets with Video Diffusion Priors](https://arxiv.org/abs/2611.37798v1)**  
  Authors: Zhiyuan Zhang, Linjun Li, Zijian Zhou, Haobo Yuan, Tiancheng Shen, Long Chen, Yichen Gong, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37798v1.pdf)  
  Keywords: controllable, diffusion model, image to video, image-to-video, video diffusion, view-consistent  
- **[Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning](https://arxiv.org/abs/2611.36916v1)**  
  Authors: Yanzhe Hu, Xiang Li, Yuzheng Zhang, Qiuyue Li, Zhijie Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36916v1.pdf)  
  Keywords: dynamics, embodied, image to video, image-to-video, physical, physical consistency, physics, physics-aware, video generation  
- **[HARU: Selective Image Protection Against Text-Guided Image-to-Video Generation](https://arxiv.org/abs/2611.35731v1)**  
  Authors: Haruki Yajima, Ching-Chun Chang, Futa Waseda, Isao Echizen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35731v1.pdf)  
  Keywords: i2v, image to video, image-to-video, video generation  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: denoising, efficient, image to video, image-to-video, temporal consistency, video editing  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: benchmark, image to video, image-to-video, text to video, text-to-video, video generation  
- **[CoSMo: A Compact Spectral Space of Body Motion in Video](https://arxiv.org/abs/2611.33296v1)**  
  Authors: Maham Tanveer, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33296v1.pdf)  
  Keywords: body motion, image to video, image-to-video, motion transfer  
- **[OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution](https://arxiv.org/abs/2611.32473v1)**  
  Authors: Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32473v1.pdf)  
  Keywords: action-conditioned, autonomous driving, benchmark, camera control, diffusion model, driving, image to video, image-to-video, robotics, video diffusion, video generation  
- **[SPAR: Self-Referenced World-Model Rewards for Physical Alignment in Video Generation](https://arxiv.org/abs/2611.31958v1)**  
  Authors: Junyi Zhang, Qichao Wang, Wenzhe Qian, Yuanchuan Wang, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31958v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gavin-jy.github.io/spar-page)  
  Keywords: dynamics, image to video, image-to-video, physical, physical plausibility, text to video, text-to-video, video generation, world model  
- **[What One Sample Cannot See: Why Fewer Denoising Steps Can Score Higher on Physics Benchmarks](https://arxiv.org/abs/2611.25632v1)**  
  Authors: Yutao Li, Chen Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25632v1.pdf)  
  Keywords: denoising, image to video, image-to-video, physical, physics, world model  
- **[Physical Laws without Physics Loss? Probing Learned Dynamics in Video World Models through Forced Response](https://arxiv.org/abs/2611.25626v1)**  
  Authors: Yutao Li, Chen Wang, Wangmeng Zuo, Hui Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.25626v1.pdf)  
  Keywords: dynamics, flow matching, image to video, image-to-video, physical, physics  

### Long Video Generation

*Showing the latest 50 out of 238 papers*

- **[Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation](https://arxiv.org/abs/2611.37541v1)**  
  Authors: Zirui Lang, Xijun Wang, Wenbiao Zhao, Runzhong Qiao, Saining Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37541v1.pdf)  
  Keywords: autoregressive, autoregressive video, denoising, evaluation, video generation  
- **[Continuo: Ledger-Based Planning and Request-Space Evaluation for Ultra-Long-Form Video Generation](https://arxiv.org/abs/2611.37030v1)**  
  Authors: Ritwik Reddy Munagala, Sai Krishna Mendu, Mahesh KMB  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37030v1.pdf)  
  Keywords: evaluation, film, long-form, long-form video, video generation  
- **[Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models](https://arxiv.org/abs/2611.36634v1)**  
  Authors: Vikhyath Kothamasu, Sandeep Kumar, Deepika Palagani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36634v1.pdf)  
  Keywords: autoregressive, denoising, video generation  
- **[ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion](https://arxiv.org/abs/2611.35314v1)**  
  Authors: Yingwei Song, Tony Zhu, Kelly Peng, Yuan Gao, Huanrui Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35314v1.pdf) | [![GitHub](https://img.shields.io/github/stars/wrencanfly/ZenAttention?style=social)](https://github.com/wrencanfly/ZenAttention)  
  Keywords: denoising, long video, streaming, video diffusion, video generation  
- **[AnyCam: Anything Can Represent Camera for Video Generation](https://arxiv.org/abs/2611.34944v1)**  
  Authors: Weijie Lyu, Zhixin Shu, Yuntian Ke, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34944v1.pdf)  
  Keywords: camera control, camera trajectory, diffusion model, dynamics, layout, streaming, trajectory, video diffusion, video generation  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: denoising, efficient, image to video, image-to-video, temporal consistency, video editing  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: autoregressive, avatar, controllable, distillation, dynamics, motion control, portrait animation, streaming, video diffusion  
- **[LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](https://arxiv.org/abs/2611.34912v1)**  
  Authors: Jiachen An, Sijie Zhao, Le Li, Hongyu Liu, Zhiyuan Li, Tianyu Yang, Xiaoyu Kong, Xunliang Cai, Yong Zhang, Chi-Man Pun, Xiaoming Wei, Xiaodong Cun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34912v1.pdf)  
  Keywords: acceleration, distillation, efficient, interactive, streaming, video diffusion  
- **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)**  
  Authors: Shaoteng Liu, Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34907v1.pdf)  
  Keywords: autoregressive, autoregressive video, benchmark, identity, interactive, long video, one-shot, video generation  
- **[WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730v1)**  
  Authors: Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados, Zike Wu, Xiyang Tan, Shenyifan Lu, Rafael Bischof, Bernd Bickel, Renjie Liao, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34730v1.pdf)  
  Keywords: controllable, dynamics, interactive, physical, physics, streaming, streaming video generation, video generation  

### Personalization & Customization

*Showing the latest 50 out of 134 papers*

- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: benchmark, diffusion transformer, evaluation, identity, video diffusion, video diffusion transformer, video editing  
- **[FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049v1)**  
  Authors: Ziyuan Zhao, Yuxuan Wu, Gus Xia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37049v1.pdf)  
  Keywords: architecture, benchmark, efficient, game, interactive, simulation, style, video generation  
- **[UltraEdit: Text-Guided Editing with Adaptive Coupling](https://arxiv.org/abs/2611.35262v1)**  
  Authors: Xinru Jiang, Armand Comas, Lei Lu, Yizhou Zhao, Xi Xiao, Chenrui Ma, Xiaomeng Yang, Xiao Wang, Octavia Camps, Lin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35262v1.pdf)  
  Keywords: benchmark, identity, video editing  
- **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)**  
  Authors: Shaoteng Liu, Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34907v1.pdf)  
  Keywords: autoregressive, autoregressive video, benchmark, identity, interactive, long video, one-shot, video generation  
- **[StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290v1)**  
  Authors: Modi Jin, Xuying Zhang, Yijing Guo, Haoran Li, Yanwen Ma, Jing Wang, Chenyu Ge, Ming-Ming Cheng, Haoyang Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34290v1.pdf)  
  Keywords: identity, long video, video generation  
- **[On-Policy Codec Distillation for Efficient All-in-One Video Generation](https://arxiv.org/abs/2611.31184v1)**  
  Authors: Boyang Wang, Kevin Blackburn-Matzen, Oindrila Saha, Matheus Gadelha, Zezhou Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31184v1.pdf)  
  Keywords: denoising, diffusion model, distillation, dit, efficient, identity, video diffusion, video generation  
- **[Diffutoon-2: Toon Shading with Video Diffusion Models](https://arxiv.org/abs/2611.30945v1)**  
  Authors: Yuze Sun, Zhongjie Duan, Yingda Chen, Jingjing Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30945v1.pdf)  
  Keywords: denoising, evaluation, human evaluation, style, video diffusion  
- **[MSBench: Benchmarking Script-Controlled Multi-Shot Text-to-Video Generation](https://arxiv.org/abs/2611.29417v1)**  
  Authors: Tao Huang, ZiHao Liang, Junhao Liu, Junzhe Li, Yuancheng Wei, Sifan Zuo, Beiming Yu, Taojin Liu, Zhuoyang Li, Bing Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29417v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://totalhuang.github.io/MSBench-page)  
  Keywords: benchmark, controllable, evaluation, style, t2v, text to video, text-to-video, video generation  
- **[XShot: Cross-Shot Video Object Insertion from a Reference Video](https://arxiv.org/abs/2611.28942v1)**  
  Authors: Bangxun Tang, Chen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28942v1.pdf)  
  Keywords: diffusion transformer, film, keyframe, one-shot, video diffusion, video diffusion transformer  
- **[MOZAIC: An Audio-Video Deepfake Benchmark for Telling What Is Fake](https://arxiv.org/abs/2611.31301v3)**  
  Authors: Shaina Raza, Mohamed Hafez, Ahmed Y. Radwan, Khalid Elgazzar, Kathryn Hume  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31301v3.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vectorinstitute.github.io/mozaic)  
  Keywords: benchmark, identity, video diffusion  

### Physical Understanding

*Showing the latest 50 out of 275 papers*

- **[Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932v1)**  
  Authors: Yihang Luo, Zunnan Xu, Shangchen Zhou, Yushi Lan, Kang Liao, Zerui Gong, Xiao-Ming Wu, Qingyi Tao, Zhonghua Wu, Bixuan Jin, Fei Wang, Zhi Hou, Xiaogang Wang, Xingang Pan, Chen Change Loy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37932v1.pdf)  
  Keywords: controllable, layout, physical, physical simulation, simulation, video generation, world model  
- **[Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference](https://arxiv.org/abs/2611.37574v1)**  
  Authors: Wenxiao Wu, Yukang Feng, Yachen Gao, Chengming Xu, Moran Li, Jingyu Li, Ming Xie, Xiaobin Hu, Xinwei Sun, Jing-Hao Xue, Nong Sang, Yanwei Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37574v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Wu-Wenxiao/CCache?style=social)](https://github.com/Wu-Wenxiao/CCache)  
  Keywords: acceleration, denoising, dynamics, video generation, video synthesis  
- **[Particle Forcing: Guiding Spatio-Temporal Layouts, Learning Physics-Aware Generation](https://arxiv.org/abs/2611.37479v1)**  
  Authors: Liang Dong, Haowen Xu, Tieyue Yin, Yunfeng Wu, Jun Sun, Songhua Liu, Yingtian Zou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37479v1.pdf)  
  Keywords: dynamics, physical, physics, physics-aware, video generation  
- **[FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation](https://arxiv.org/abs/2611.37090v1)**  
  Authors: Mingju Gao, Zhaoxu Sun, Fan Jiang, Ziyu Zhu, Mengchao Wang, Chiyu Wang, Qiuyu Ding, Mu Xu, Hao Tang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37090v1.pdf)  
  Keywords: physical, physics, physics-aware, video diffusion, video generation  
- **[World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003v1)**  
  Authors: Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37003v1.pdf)  
  Keywords: distillation, dit, dynamics, video generation  
- **[Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning](https://arxiv.org/abs/2611.36916v1)**  
  Authors: Yanzhe Hu, Xiang Li, Yuzheng Zhang, Qiuyue Li, Zhijie Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36916v1.pdf)  
  Keywords: dynamics, embodied, image to video, image-to-video, physical, physical consistency, physics, physics-aware, video generation  
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v1)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v1.pdf)  
  Keywords: dynamics, multi-view video, multi-view video generation, physics, simulation, trajectory, video generation  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: autonomous driving, benchmark, controllable, diffusion transformer, distillation, driving, dynamics, layout, physical, trajectory, video world model, world model  
- **[EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data](https://arxiv.org/abs/2611.35934v1)**  
  Authors: Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35934v1.pdf)  
  Keywords: multi-view video, multi-view video generation, physical, robot learning, video generation  
- **[AnyCam: Anything Can Represent Camera for Video Generation](https://arxiv.org/abs/2611.34944v1)**  
  Authors: Weijie Lyu, Zhixin Shu, Yuntian Ke, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34944v1.pdf)  
  Keywords: camera control, camera trajectory, diffusion model, dynamics, layout, streaming, trajectory, video diffusion, video generation  

### Surveys & Benchmarks

*Showing the latest 50 out of 319 papers*

- **[Edit the Shoot, Not the Shot: Aesthetic Portrait Reshooting with Video Action Simulators](https://arxiv.org/abs/2611.37825v1)**  
  Authors: Shen Ou-Yang, Dong Chen, Xianhui Lin, Xiaoming Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37825v1.pdf)  
  Keywords: benchmark, camera control, diffusion model, video diffusion  
- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: benchmark, diffusion transformer, evaluation, identity, video diffusion, video diffusion transformer, video editing  
- **[Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation](https://arxiv.org/abs/2611.37541v1)**  
  Authors: Zirui Lang, Xijun Wang, Wenbiao Zhao, Runzhong Qiao, Saining Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37541v1.pdf)  
  Keywords: autoregressive, autoregressive video, denoising, evaluation, video generation  
- **[FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049v1)**  
  Authors: Ziyuan Zhao, Yuxuan Wu, Gus Xia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37049v1.pdf)  
  Keywords: architecture, benchmark, efficient, game, interactive, simulation, style, video generation  
- **[Continuo: Ledger-Based Planning and Request-Space Evaluation for Ultra-Long-Form Video Generation](https://arxiv.org/abs/2611.37030v1)**  
  Authors: Ritwik Reddy Munagala, Sai Krishna Mendu, Mahesh KMB  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37030v1.pdf)  
  Keywords: evaluation, film, long-form, long-form video, video generation  
- **[SAGA: A Surgical Agentic Generation Architecture for Perception-in-the-Loop Controllable Video Generation](https://arxiv.org/abs/2611.37029v1)**  
  Authors: Qirui Zhong, Juncheng Wang, Shujun Wang, Cheng Xue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37029v1.pdf)  
  Keywords: architecture, benchmark, controllable, evaluation, trajectory, video generation, video synthesis  
- **[InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing](https://arxiv.org/abs/2611.36998v1)**  
  Authors: Zhengtong Zhu, Wenjie Dong, Zhi Xu, He Wang, Yudong Zhu, Xin Ouyang, Chen Zhu, Jiaqing Fan, Liwei Qian, Xin Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36998v1.pdf)  
  Keywords: benchmark, efficient, instruction-guided, video editing  
- **[CodingVBench: Rethinking Video Quality Evaluation Beyond Generative Models](https://arxiv.org/abs/2611.36927v1)**  
  Authors: Yuxia Zhu, Junhan Zhu, Shiying Zhang, Xinglong Xu, Linzhuang Sun, Hao Liang, Caijun Jia, Qifeng Cai, Jincen Luo, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36927v1.pdf)  
  Keywords: benchmark, evaluation, video generation  
- **[ReelCodeBench: Can Frontier LLMs Edit What They Rebuild?](https://arxiv.org/abs/2611.36565v1)**  
  Authors: Hohin Kwan, Hongyu Li, Hao Yu, Chi Hsu Tsai, Pei Yang, Houyuan Chen, Si Liu, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36565v1.pdf)  
  Keywords: benchmark, video generation  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: autonomous driving, benchmark, controllable, diffusion transformer, distillation, driving, dynamics, layout, physical, trajectory, video world model, world model  

### Text-to-Video Generation

*Showing the latest 50 out of 116 papers*

- **[ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment](https://arxiv.org/abs/2611.37688v1)**  
  Authors: Hamza Farach, Renaud Vandeghen, Fida Mohammad Thoker, Bernard Ghanem, Anthony Cioppa  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37688v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uliege-viulab.github.io/vifclip)  
  Keywords: multi-modal, text to video, text-to-video  
- **[Scene-Graph Steering for Video Diffusion Models](https://arxiv.org/abs/2611.37241v1)**  
  Authors: Leonardo Stoppani, Donald Shenaj, Davide Bacciu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37241v1.pdf)  
  Keywords: layout, t2v, text to video, text-to-video, video diffusion, video generation  
- **[EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving](https://arxiv.org/abs/2611.35159v1)**  
  Authors: Philip Jacobson, Xin Ye, Jiaming Liu, Sungheon Park, Xinyue Wang, Zhen Li, Yimeng Zhang, Burhan Yaman  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35159v1.pdf)  
  Keywords: architecture, autonomous driving, driving, evaluation, text to video, text-to-video, trajectory  
- **[PoVi: Agentic Poetry-to-Video Generation with Knowledge Grounding and Figurative Understanding](https://arxiv.org/abs/2611.34690v1)**  
  Authors: Yuxia Zhu, Shiying Zhang, Lingzhuang Sun, Song Yang, Siheng Wu, Xinglong Xu, Sizhe Qiu, Hao Liang, Cheng Tan, Asher Qin, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34690v1.pdf)  
  Keywords: benchmark, text to video, text-to-video, video generation, video synthesis  
- **[Neural Rendering Compiler: Generative Video Models as Programmable Renderers](https://arxiv.org/abs/2611.34680v1)**  
  Authors: Yuxia Zhu, Xinglong Xu, Hao Liang, Linzhuang Sun, Caijun Jia, Qifeng Cai, Jincen Luo, Lei Li, Alden Cai, Asher Qin, Wentao Zhang, Cheng Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34680v1.pdf)  
  Keywords: benchmark, image to video, image-to-video, text to video, text-to-video, video generation  
- **[SceneDesigner++: A Unified 9-DoF Pose Control Framework for T2I and T2V Generation](https://arxiv.org/abs/2611.34461v1)**  
  Authors: Xincheng Shuai, Zhenyuan Qin, Henghui Ding, Dacheng Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34461v1.pdf)  
  Keywords: benchmark, camera control, camera motion, t2v, text to video, text-to-video  
- **[TokenMatte: Unlocking T2V Diffusion Priors for Pixel-Native Video Matting](https://arxiv.org/abs/2611.32675v1)**  
  Authors: Zanyi Wang, Dengyang Jiang, Fengfei Yu, Shilong Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32675v1.pdf)  
  Keywords: dit, t2v, text to video, text-to-video, video diffusion, video dit  
- **[SPAR: Self-Referenced World-Model Rewards for Physical Alignment in Video Generation](https://arxiv.org/abs/2611.31958v1)**  
  Authors: Junyi Zhang, Qichao Wang, Wenzhe Qian, Yuanchuan Wang, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31958v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gavin-jy.github.io/spar-page)  
  Keywords: dynamics, image to video, image-to-video, physical, physical plausibility, text to video, text-to-video, video generation, world model  
- **[OnCache: Learning Dynamic Caching Schedules for Efficient Diffusion Inference](https://arxiv.org/abs/2611.29480v1)**  
  Authors: Zhikang Xie, Xichen Ye, Yifan Wu, Yuxuan Liu, Qianlong Wang, Haoshen Yu, Peizhu Gong, Weizhong Zhang, Cheng Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29480v1.pdf)  
  Keywords: denoising, dynamics, efficient, t2v, trajectory, video generation  
- **[HorizonFlow: Few-Step Video Distillation in 600 Iterations](https://arxiv.org/abs/2611.29431v1)**  
  Authors: Xianglong Guo, Haobo Xu, Zanyi Wang, Zhen Lei, Chang Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29431v1.pdf) | [![GitHub](https://img.shields.io/github/stars/XIANGLONGGUO/HorizonFlow-repo?style=social)](https://github.com/XIANGLONGGUO/HorizonFlow-repo)  
  Keywords: distillation, dynamics, layout, t2v, video generation  

### Video Editing

*Showing the latest 50 out of 86 papers*

- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: benchmark, diffusion transformer, evaluation, identity, video diffusion, video diffusion transformer, video editing  
- **[InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing](https://arxiv.org/abs/2611.36998v1)**  
  Authors: Zhengtong Zhu, Wenjie Dong, Zhi Xu, He Wang, Yudong Zhu, Xin Ouyang, Chen Zhu, Jiaqing Fan, Liwei Qian, Xin Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36998v1.pdf)  
  Keywords: benchmark, efficient, instruction-guided, video editing  
- **[HumanCtrl-Bench: Evaluating Controllability in Human-Centric Audiovisual Generation and Editing](https://arxiv.org/abs/2611.36824v1)**  
  Authors: Xiyang Li, Tengjie Li, Tao Liu, Rong Qin, Ke Lin, Youzheng Wu, Xiaodong He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36824v1.pdf)  
  Keywords: video editing  
- **[VideoBanana: Agentic Multi-Turn Conversational Video Editing](https://arxiv.org/abs/2611.35928v1)**  
  Authors: Jiayi Zhang, Xiangbo Gao, Vardhan Dongre, Franck Dernoncourt, Ryan A. Rossi, Zhengzhong Tu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35928v1.pdf) | [![GitHub](https://img.shields.io/github/stars/taco-group/VideoBanana?style=social)](https://github.com/taco-group/VideoBanana)  
  Keywords: benchmark, evaluation, instruction-guided, video editing  
- **[TriDiT: Accelerating Video Editing via Dynamic Source Token Compression](https://arxiv.org/abs/2611.35927v1)**  
  Authors: Han Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35927v1.pdf)  
  Keywords: denoising, dit, efficient, layout, sparse attention, video editing  
- **[DuoEdit: A Unified Local Video Editing Model Learning Only Two Primitive Operators](https://arxiv.org/abs/2611.35509v1)**  
  Authors: Jiayi Wu, Haoming Cai, Cornelia Fermuller, Yezhou Yang, Furong Huang, Christopher Metzler, Yiannis Aloimonos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35509v1.pdf)  
  Keywords: trajectory, video editing  
- **[TACO-Zero: Zero-Shot Multi-Reference Compositional Video Editing](https://arxiv.org/abs/2611.35430v1)**  
  Authors: Samuel Teodoro, Soo Ye Kim, Jihyong Oh, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35430v1.pdf)  
  Keywords: benchmark, denoising, instruction-based video editing, video editing  
- **[UltraEdit: Text-Guided Editing with Adaptive Coupling](https://arxiv.org/abs/2611.35262v1)**  
  Authors: Xinru Jiang, Armand Comas, Lei Lu, Yizhou Zhao, Xi Xiao, Chenrui Ma, Xiaomeng Yang, Xiao Wang, Octavia Camps, Lin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35262v1.pdf)  
  Keywords: benchmark, identity, video editing  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: denoising, efficient, image to video, image-to-video, temporal consistency, video editing  
- **[PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics](https://arxiv.org/abs/2611.29184v1)**  
  Authors: Conghan Yue, Yuanjie Chen, Yunyan Xiao, Zeyu Peng, Xingsong Ye, Ya Gao, Yanglin Huang, WeiYao Zhang, Yue Han, Zhineng Chen, Yu-Gang Jiang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29184v1.pdf)  
  Keywords: benchmark, dynamics, physical, video editing  

### Video Inpainting & Completion

- **[Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation](https://arxiv.org/abs/2611.37173v1)**  
  Authors: Ji Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37173v1.pdf)  
  Keywords: flow matching, video diffusion, video prediction  
- **[ChangeWAM: Bidirectional Change Guidance for World-Action Models](https://arxiv.org/abs/2611.36356v1)**  
  Authors: Hanxue Zhang, Baole Fang, Yating Wang, Mulin Yu, Tao Lu, Junting Dong, Chunhua Shen, Qingsong Yao, Haoyu Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36356v1.pdf)  
  Keywords: action-conditioned, video generation, video prediction  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: embodied, physical, video generation, video prediction, world model  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: diffusion transformer, latent video, long video, video generation, video prediction  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v2)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minyangli.github.io/driftwam-project-page)  
  Keywords: consistency distillation, denoising, distillation, efficient, trajectory, video generation, video prediction  
- **[Wrist-Camera Video Diffusion as Generalizable Robot Policies](https://arxiv.org/abs/2611.31079v1)**  
  Authors: Jingyuan Liu, Yongwei Chen, Yishan Yang, Zexin He, Xingang Pan, Zhi Hou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31079v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wrist-video-policy.github.io)  
  Keywords: video diffusion, video prediction  
- **[Inertial Video World Models](https://arxiv.org/abs/2611.22314v1)**  
  Authors: Yuan Gao, Fan Xu, Yu Guo, Yuxu Lu, Zhengru Fang, Hao Wu, Xiaomeng Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22314v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YuanGao-YG/InertialWorld?style=social)](https://github.com/YuanGao-YG/InertialWorld)  
  Keywords: action-conditioned, autoregressive, dynamics, game, physical, simulation, video prediction, video world model, world model  
- **[FloMo: 3D Scene Flow as a World Action Model Intermediate for Learning from Human Video](https://arxiv.org/abs/2611.05062v2)**  
  Authors: Jeremy Collins, Namra Patel, Ayush Agarwal, Shitij Govil, Animesh Garg  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.05062v2.pdf)  
  Keywords: video generation, video prediction  
- **[Future Representation Distillation for Imagination-free World Action Models](https://arxiv.org/abs/2611.04527v2)**  
  Authors: Jaehyeong Jo, Sangwon Jang, Sihyun Yu, Seonghyeon Ye, Yekyung Nah, Hojung Jung, Kimin Lee, Sung Ju Hwang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.04527v2.pdf)  
  Keywords: denoising, diffusion model, distillation, video denoising, video diffusion, video prediction  
- **[Synthetic Realities: Evaluating Human Ability to Distinguish AIGenerated Videos from Real Footage](https://arxiv.org/abs/2611.01990v1)**  
  Authors: Danyal Sarfraz, Raja Mubashar Karim, KwanMyung Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01990v1.pdf)  
  Keywords: evaluation, film, image to video, image-to-video, outpainting, text to video, text-to-video, video outpainting, video synthesis  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 176 papers*

- **[Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference](https://arxiv.org/abs/2611.37574v1)**  
  Authors: Wenxiao Wu, Yukang Feng, Yachen Gao, Chengming Xu, Moran Li, Jingyu Li, Ming Xie, Xiaobin Hu, Xinwei Sun, Jing-Hao Xue, Nong Sang, Yanwei Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37574v1.pdf) | [![GitHub](https://img.shields.io/github/stars/Wu-Wenxiao/CCache?style=social)](https://github.com/Wu-Wenxiao/CCache)  
  Keywords: acceleration, denoising, dynamics, video generation, video synthesis  
- **[Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation](https://arxiv.org/abs/2611.37541v1)**  
  Authors: Zirui Lang, Xijun Wang, Wenbiao Zhao, Runzhong Qiao, Saining Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37541v1.pdf)  
  Keywords: autoregressive, autoregressive video, denoising, evaluation, video generation  
- **[Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models](https://arxiv.org/abs/2611.36634v1)**  
  Authors: Vikhyath Kothamasu, Sandeep Kumar, Deepika Palagani  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36634v1.pdf)  
  Keywords: autoregressive, denoising, video generation  
- **[TriDiT: Accelerating Video Editing via Dynamic Source Token Compression](https://arxiv.org/abs/2611.35927v1)**  
  Authors: Han Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35927v1.pdf)  
  Keywords: denoising, dit, efficient, layout, sparse attention, video editing  
- **[TACO-Zero: Zero-Shot Multi-Reference Compositional Video Editing](https://arxiv.org/abs/2611.35430v1)**  
  Authors: Samuel Teodoro, Soo Ye Kim, Jihyong Oh, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35430v1.pdf)  
  Keywords: benchmark, denoising, instruction-based video editing, video editing  
- **[ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion](https://arxiv.org/abs/2611.35314v1)**  
  Authors: Yingwei Song, Tony Zhu, Kelly Peng, Yuan Gao, Huanrui Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35314v1.pdf) | [![GitHub](https://img.shields.io/github/stars/wrencanfly/ZenAttention?style=social)](https://github.com/wrencanfly/ZenAttention)  
  Keywords: denoising, long video, streaming, video diffusion, video generation  
- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: denoising, efficient, image to video, image-to-video, temporal consistency, video editing  
- **[Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models](https://arxiv.org/abs/2611.34813v1)**  
  Authors: Dezhi Luo, Fengyuan Yu, Haotian Zhang, Zehong Zhao, Ran Ji, Siyuan An, Huayi Qin, Qingying Gao, Zhongang Cai, Lei Yang, Ziqi Huang, Ruisi Wang, Maijunxian Wang, Hokin Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34813v1.pdf)  
  Keywords: denoising, video generation  
- **[TORE: Token-Wise Taylor Order Selection via Decomposed Residual Error Estimation for Diffusion Acceleration](https://arxiv.org/abs/2611.34261v1)**  
  Authors: Lei Tang, Baoquan Zhang, Yakun Zhang, Yunming Ye  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34261v1.pdf)  
  Keywords: acceleration, denoising, evaluation, video generation  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v2)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minyangli.github.io/driftwam-project-page)  
  Keywords: consistency distillation, denoising, distillation, efficient, trajectory, video generation, video prediction  

### World Models & Simulation

*Showing the latest 50 out of 245 papers*

- **[Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932v1)**  
  Authors: Yihang Luo, Zunnan Xu, Shangchen Zhou, Yushi Lan, Kang Liao, Zerui Gong, Xiao-Ming Wu, Qingyi Tao, Zhonghua Wu, Bixuan Jin, Fei Wang, Zhi Hou, Xiaogang Wang, Xingang Pan, Chen Change Loy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37932v1.pdf)  
  Keywords: controllable, layout, physical, physical simulation, simulation, video generation, world model  
- **[FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049v1)**  
  Authors: Ziyuan Zhao, Yuxuan Wu, Gus Xia  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37049v1.pdf)  
  Keywords: architecture, benchmark, efficient, game, interactive, simulation, style, video generation  
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v1)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v1.pdf)  
  Keywords: dynamics, multi-view video, multi-view video generation, physics, simulation, trajectory, video generation  
- **[ChangeWAM: Bidirectional Change Guidance for World-Action Models](https://arxiv.org/abs/2611.36356v1)**  
  Authors: Hanxue Zhang, Baole Fang, Yating Wang, Mulin Yu, Tao Lu, Junting Dong, Chunhua Shen, Qingsong Yao, Haoyu Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36356v1.pdf)  
  Keywords: action-conditioned, video generation, video prediction  
- **[BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334v1)**  
  Authors: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36334v1.pdf)  
  Keywords: autonomous driving, benchmark, controllable, diffusion transformer, distillation, driving, dynamics, layout, physical, trajectory, video world model, world model  
- **[FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning](https://arxiv.org/abs/2611.35735v1)**  
  Authors: Zhiyang Guo, Yanni Zhang, Hanlei Guo, Haolin Lu, Alan Zhao, Ran Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35735v1.pdf)  
  Keywords: driving, interactive, video generation  
- **[SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice](https://arxiv.org/abs/2611.35609v1)**  
  Authors: Yu Liu, Jialiang Zhang, Haitao Lin, Ziyi Cai, Yanqi Bao, Zhitong Huang, He Zhang, Shuo Wang, Zipei Fan, Jingbo Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35609v1.pdf)  
  Keywords: diffusion transformer, embodied, video diffusion, video diffusion transformer, world model  
- **[LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](https://arxiv.org/abs/2611.34912v1)**  
  Authors: Jiachen An, Sijie Zhao, Le Li, Hongyu Liu, Zhiyuan Li, Tianyu Yang, Xiaoyu Kong, Xunliang Cai, Yong Zhang, Chi-Man Pun, Xiaoming Wei, Xiaodong Cun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34912v1.pdf)  
  Keywords: acceleration, distillation, efficient, interactive, streaming, video diffusion  
- **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)**  
  Authors: Shaoteng Liu, Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34907v1.pdf)  
  Keywords: autoregressive, autoregressive video, benchmark, identity, interactive, long video, one-shot, video generation  
- **[WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730v1)**  
  Authors: Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados, Zike Wu, Xiyang Tan, Shenyifan Lu, Rafael Bischof, Bernd Bickel, Renjie Liao, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34730v1.pdf)  
  Keywords: controllable, dynamics, interactive, physical, physics, streaming, streaming video generation, video generation  



## Classic Papers
- **[Video Diffusion Models](https://arxiv.org/abs/2204.03458)** (NeurIPS 2022)  
  Authors: Jonathan Ho, Tim Salimans, Alexey Gritsenko, William Chan, Mohammad Norouzi, David J. Fleet  
  Keywords: Video Diffusion, Generative Model, Unconditional Video Generation

- **[Align your Latents: High-Resolution Video Synthesis with Latent Diffusion Models](https://arxiv.org/abs/2304.08818)** (CVPR 2023)  
  Authors: Andreas Blattmann, Robin Rombach, Huan Ling, Tim Dockhorn, Seung Wook Kim, Sanja Fidler, Karsten Kreis  
  Keywords: Latent Video Diffusion, Text-to-Video, High-Resolution

- **[Stable Video Diffusion: Scaling Latent Video Diffusion Models to Large Datasets](https://arxiv.org/abs/2311.15127)** (2023)  
  Authors: Andreas Blattmann, Tim Dockhorn, Sumith Kulal, Daniel Menber, Maciej Kilian, Dominik Lorenz, et al.  
  Code: 🔗 [GitHub](https://github.com/Stability-AI/generative-models)  
  Keywords: Image-to-Video, Latent Video Diffusion, Large-Scale Training

- **[Sora: Video Generation Models as World Simulators](https://openai.com/research/video-generation-models-as-world-simulators)** (OpenAI, 2024)  
  Authors: OpenAI  
  Keywords: Text-to-Video, World Simulator, Diffusion Transformer, Long Video

- **[CogVideoX: Text-to-Video Diffusion Models with An Expert Transformer](https://arxiv.org/abs/2408.06072)** (2024)  
  Authors: Zhuoyi Yang, Jiayan Teng, Wendi Zheng, Ming Ding, Shiyu Huang, et al.  
  Code: 🔗 [GitHub](https://github.com/THUDM/CogVideo)  
  Keywords: Text-to-Video, Diffusion Transformer, Expert Transformer

## Open Source Projects
- [CogVideo](https://github.com/THUDM/CogVideo) - Text-to-video generation with CogVideoX series models (Tsinghua & Zhipu AI)
- [Open-Sora](https://github.com/hpcaitech/Open-Sora) - Open-source Sora-like video generation framework
- [Open-Sora-Plan](https://github.com/PKU-YuanGroup/Open-Sora-Plan) - Reproducing Sora with an open-source plan
- [HunyuanVideo](https://github.com/Tencent/HunyuanVideo) - Tencent's large-scale video generation model
- [Wan2.1](https://github.com/Wan-Video/Wan2.1) - Alibaba's open-source video generation model
- [AnimateDiff](https://github.com/guoyww/AnimateDiff) - Animate personalized text-to-image models without specific tuning
- [Stable Video Diffusion](https://github.com/Stability-AI/generative-models) - Stability AI's video generation models
- [ModelScope Text-to-Video](https://github.com/modelscope/modelscope) - ModelScope text-to-video synthesis

## Tutorials & Blogs
- [Video Generation Models as World Simulators](https://openai.com/research/video-generation-models-as-world-simulators) - OpenAI's Sora technical report
- [A Survey on Video Diffusion Models](https://arxiv.org/abs/2310.10647) - Comprehensive survey on video diffusion
- [Diffusion Models: A Comprehensive Survey](https://arxiv.org/abs/2209.00796) - Foundation knowledge on diffusion models

## 📋 Project Features

### 🛠️ Core Features
- **Unified CLI** (`main.py`): Single entry point with `init`, `search`, `suggest`, `export-bib`, `readme` subcommands
- **Interactive Config Wizard**: Guided setup for keywords, domains, time range, and API keys via `python main.py init`
- **Custom Search Keywords**: Configure keywords for title, abstract, or both; with arXiv domain filtering (`cs.CV`, `cs.AI`, `cs.MM`, etc.)
- **Time Range Filtering**: Relative periods (`30d`, `6m`, `1y`, `2y`) or absolute date ranges (`YYYY-MM-DD` to `YYYY-MM-DD`)
- **Smart Link Extraction**: Auto-classifies URLs from abstracts into GitHub, project page, dataset, video, demo, HuggingFace links
- **BibTeX Export**: Fetch BibTeX from arXiv official API; export to `.bib` files with category and date filters
- **LLM Keyword Suggestion**: Input paper titles or arXiv IDs to auto-generate optimized search keywords via OpenAI-compatible API
- **Automated Paper Collection**: Daily automatic crawling with GitHub Actions
- **Intelligent Classification**: Auto-categorize papers into 16 topics (T2V, I2V, Video Editing, Controllable Generation, World Models, etc.)

### 🛠️ Technical Features
- **Robust Error Handling**: Multi-layer retry and fallback strategies ensure stable operation
- **GitHub Actions Integration**: Automated CI/CD workflows for daily updates
- **Multi-type Link Badges**: README entries display PDF, GitHub (with stars), Project, Dataset, Video, Demo, HuggingFace, and Citation badges
- **Detailed Logging**: Comprehensive logging for debugging and monitoring
- **Cross-Platform**: Support for Windows/Linux/macOS

### 📚 Data Output
- **Paper JSON files** (`data/papers_YYYY-MM-DD.json`): Full paper metadata with title, authors, abstract, links, keywords, BibTeX
- **BibTeX files** (`output/*.bib`): Ready-to-use bibliography files for LaTeX
- **Auto-generated README**: Categorized and formatted paper listings

## 🚀 Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Interactive Setup (Recommended)

```bash
python main.py init
```

This wizard walks you through:
- Setting search keywords (for title, abstract, or both)
- Selecting arXiv domains (e.g., `cs.CV`, `cs.AI`, `cs.MM`)
- Configuring time range (relative like `6m`/`1y`, or absolute dates)
- Setting max results
- Optionally configuring an OpenAI-compatible API key for keyword suggestion

### 3. Search Papers

```bash
# Search with settings from user_config.json
python main.py search

# Override: fetch 200 papers from the last 6 months, include BibTeX
python main.py search --max-results 200 --recent 6m --bibtex

# Search with absolute date range
python main.py search --date-from 2024-01-01 --date-to 2025-01-01

# Include citation counts from Semantic Scholar
python main.py search --citations
```

### 4. Export BibTeX

```bash
# Export all papers from the latest data file
python main.py export-bib --output output/references.bib

# Export only "Text-to-Video Generation" papers
python main.py export-bib --category "Text-to-Video Generation" --output output/t2v.bib

# Export papers from a specific date range
python main.py export-bib --date-from 2024-06-01 --date-to 2025-01-01 --output output/recent.bib
```

### 5. LLM Keyword Suggestion

```bash
# Generate keywords from paper titles
python main.py suggest --titles "Video Diffusion Models" "Stable Video Diffusion"

# Generate from arXiv IDs (auto-fetches titles)
python main.py suggest --arxiv-ids 2204.03458 2311.15127

# Auto-write suggested keywords to config
python main.py suggest --titles "Sora" "CogVideoX" --apply

# Use a custom API endpoint (e.g., DeepSeek)
python main.py suggest --titles "Paper Title" --base-url https://api.deepseek.com/v1 --api-key sk-xxx --model deepseek-chat
```

### 6. Generate README

```bash
# Basic README
python main.py readme

# Include latest papers section and abstracts
python main.py readme --show-latest --show-abstracts
```

### Configuration File

All settings are stored in `data/user_config.json`:

```json
{
  "search": {
    "keywords": {
      "both_abstract_and_title": ["video diffusion", "video generation", "text-to-video", "video-to-video"],
      "abstract_only": ["diffusion-based video generation", "flow-based video generation"],
      "title_only": ["world foundation model", "world simulator", "video tokenizer"]
    },
    "domains": ["cs.CV", "cs.AI", "cs.MM", "cs.LG", "cs.RO", "cs.GR", "eess.IV"],
    "time_range": {
      "mode": "relative",
      "relative": "1y"
    },
    "max_results": 1000
  },
  "api_keys": {
    "openai_api_key": "",
    "openai_base_url": "https://api.openai.com/v1",
    "openai_model": "gpt-4o-mini"
  }
}
```

## Contribution Guidelines
Feel free to submit Pull Requests to improve this list! Please follow these formats:
- Paper entry format: `**[Paper Title](link)** - Brief description`
- Project entry format: `[Project Name](link) - Project description`

## License
[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/) 
