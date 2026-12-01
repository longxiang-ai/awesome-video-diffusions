# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-video-diffusions/)**: an interactive paper map, monthly trends, topic network, co-author network and author rankings of every tracked paper.

> Last Update: 2026-12-01 14:35:48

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

- [3D-aware Video Generation](#3d-aware-video-generation) (55 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (184 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (383 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (46 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (324 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (43 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (74 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (232 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (132 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (277 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (316 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (113 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (88 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (23 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (177 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (247 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

*Showing the latest 50 out of 55 papers*

- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: driving, efficient, flow matching, multi-view video, multi-view video generation, video generation  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, autoregressive, denoising, distillation, driving, efficient, novel view, simulation, trajectory, video diffusion  
- **[RigRecast: Large-Baseline Re-observation of Dynamic Driving Scenes](https://arxiv.org/abs/2611.39573v1)**  
  Authors: Yizhao Han, Xuan Yang, Kai Liu, Yifei Tong, Tianxing Shi, Ziyang Huang, Hao Zhu, Xiao-Xiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39573v1.pdf)  
  Keywords: camera-conditioned, driving, video generation  
- **[PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video](https://arxiv.org/abs/2611.39370v1)**  
  Authors: Jiafu He, Chunyu Song, Dingxi Yang, Wenqi Guo, Zhijin Qin, Zhongqing Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39370v1.pdf)  
  Keywords: camera control, novel view, video generation  
- **[Let It Glow: Controllable Emissification of Non-Emissive Textured 3D Assets with Video Diffusion Priors](https://arxiv.org/abs/2611.37798v1)**  
  Authors: Zhiyuan Zhang, Linjun Li, Zijian Zhou, Haobo Yuan, Tiancheng Shen, Long Chen, Yichen Gong, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37798v1.pdf)  
  Keywords: controllable, diffusion model, image to video, image-to-video, video diffusion, view-consistent  
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v2)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v2.pdf)  
  Keywords: dynamics, multi-view video, multi-view video generation, physics, simulation, trajectory, video generation  
- **[EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data](https://arxiv.org/abs/2611.35934v2)**  
  Authors: Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.35934v2.pdf)  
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

### Applications

*Showing the latest 50 out of 184 papers*

- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: benchmark, controllable, diffusion transformer, efficient, embodied, robotics, video diffusion, world model  
- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: driving, efficient, flow matching, multi-view video, multi-view video generation, video generation  
- **[PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807v1)**  
  Authors: Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu, Tiantian Geng, Chenye Wang, Yuyao Zhang, Sirui Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40807v1.pdf)  
  Keywords: acceleration, embodied, evaluation, physical, physical consistency, physics, video generation  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, autoregressive, denoising, distillation, driving, efficient, novel view, simulation, trajectory, video diffusion  
- **[From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling](https://arxiv.org/abs/2611.39936v1)**  
  Authors: Haoran Shi, Zhixin Wu, Chenxi Zheng, Cheng Xu, Qiang Huang, Shengfeng He, Yangyang Xu, Jun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39936v1.pdf)  
  Keywords: action-conditioned, distillation, robot learning, simulation, video generation, video synthesis, world model  
- **[RigRecast: Large-Baseline Re-observation of Dynamic Driving Scenes](https://arxiv.org/abs/2611.39573v1)**  
  Authors: Yizhao Han, Xuan Yang, Kai Liu, Yifei Tong, Tianxing Shi, Ziyang Huang, Hao Zhu, Xiao-Xiao Long  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39573v1.pdf)  
  Keywords: camera-conditioned, driving, video generation  
- **[LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture](https://arxiv.org/abs/2611.38945v1)**  
  Authors: Jiasong Feng, Chen Liu, Zhanjie Zhang, Yimeng Li, Mofan Zhou, Kun Zhan, Qilong Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38945v1.pdf)  
  Keywords: architecture, autonomous driving, benchmark, driving, efficient, evaluation, video generation, world model  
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

### Architecture & Efficiency

*Showing the latest 50 out of 383 papers*

- **[Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](https://arxiv.org/abs/2611.41909v1)**  
  Authors: Xu He, Runqi Wang, Hejia Chen, Jiaming Zhang, Haoxian Zhang, Songlin Tang, Changyuan Zheng, Yifan Xu, Minghong Cai, Liyang Chen, Yiran Qiao, Pengfei Wan, Zhiyong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41909v1.pdf)  
  Keywords: autoregressive, diffusion transformer, interactive, streaming, video diffusion, video generation, video synthesis  
- **[DiffRAC: Repetitive Action Counting with Video Diffusion Motion Priors](https://arxiv.org/abs/2611.41907v1)**  
  Authors: Junyuan Xiao, Guangmo Yi, Jingqi Tian, Cheng Chen, Lionel Z. Wang, Wenming Yang, Xinjie Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41907v1.pdf)  
  Keywords: diffusion transformer, video diffusion, video diffusion transformer  
- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: benchmark, controllable, diffusion transformer, efficient, embodied, robotics, video diffusion, world model  
- **[Blur2Dynamics: Adapting Video Encoders to Infer Latent-Video Features from a Single Blurred Image](https://arxiv.org/abs/2611.41561v1)**  
  Authors: Harshana Weligampola, Tharindu Wickramasinghe, Yu Yuan, Stanley H. Chan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41561v1.pdf)  
  Keywords: dynamics, latent video, video generation  
- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: driving, efficient, flow matching, multi-view video, multi-view video generation, video generation  
- **[KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control](https://arxiv.org/abs/2611.40827v1)**  
  Authors: Mo Song, Sen Dong, Ruiliang Zhou, Zhijie Yang, Yan Wang, Yuanzhe Li, Qinqin Chen, Jingyu Xin, Kang He, Chengru Song, Hayden Kwok-Hay So  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40827v1.pdf)  
  Keywords: denoising, efficient, video generation  
- **[PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807v1)**  
  Authors: Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu, Tiantian Geng, Chenye Wang, Yuyao Zhang, Sirui Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40807v1.pdf)  
  Keywords: acceleration, embodied, evaluation, physical, physical consistency, physics, video generation  
- **[ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories](https://arxiv.org/abs/2611.40621v1)**  
  Authors: Ao Tian, Yibo Qiu, Shu'ang Sun, Mingzhai Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40621v1.pdf)  
  Keywords: diffusion transformer, trajectory, video diffusion, video diffusion transformer, video generation  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, autoregressive, denoising, distillation, driving, efficient, novel view, simulation, trajectory, video diffusion  
- **[TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](https://arxiv.org/abs/2611.39940v1)**  
  Authors: Ziyi Yang, Yi-Hua Huang, Chirui Chang, Xiaojuan Qi, Guandao Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39940v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ingra14m.github.io/TSD-website)  
  Keywords: architecture, distillation, identity, interactive, trajectory, video diffusion, video generation  

### Audio & Multi-modal

- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: audio-video generation, instruction-guided, sound, video editing, video generation  
- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**  
  Authors: Zhenghan Chen, Zekai Shao, Leting Cheng, Xin Lin, Siming Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41298v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://avcodeedit.github.io)  
  Keywords: benchmark, evaluation, joint audio-video, video editing, video generation  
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

### Controllable Generation

*Showing the latest 50 out of 324 papers*

- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: benchmark, controllable, diffusion transformer, efficient, embodied, robotics, video diffusion, world model  
- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: benchmark, camera control, camera trajectory, motion control, trajectory, video generation, video to video, video-to-video  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: audio-video generation, instruction-guided, sound, video editing, video generation  
- **[ClayBench: Evaluating Text-to-Clay-to-Video Generation](https://arxiv.org/abs/2611.40848v1)**  
  Authors: Hohin Kwan, Xianghao Kong, Songlin Yang, Xuyi Yang, Zeyu Zhang, Lvmin Zhang, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40848v1.pdf)  
  Keywords: benchmark, camera motion, i2v, image to video, image-to-video, layout, video generation  
- **[ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories](https://arxiv.org/abs/2611.40621v1)**  
  Authors: Ao Tian, Yibo Qiu, Shu'ang Sun, Mingzhai Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40621v1.pdf)  
  Keywords: diffusion transformer, trajectory, video diffusion, video diffusion transformer, video generation  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, autoregressive, denoising, distillation, driving, efficient, novel view, simulation, trajectory, video diffusion  
- **[TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](https://arxiv.org/abs/2611.39940v1)**  
  Authors: Ziyi Yang, Yi-Hua Huang, Chirui Chang, Xiaojuan Qi, Guandao Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39940v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ingra14m.github.io/TSD-website)  
  Keywords: architecture, distillation, identity, interactive, trajectory, video diffusion, video generation  
- **[From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling](https://arxiv.org/abs/2611.39936v1)**  
  Authors: Haoran Shi, Zhixin Wu, Chenxi Zheng, Cheng Xu, Qiang Huang, Shengfeng He, Yangyang Xu, Jun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39936v1.pdf)  
  Keywords: action-conditioned, distillation, robot learning, simulation, video generation, video synthesis, world model  
- **[SCENARIO: Physically Controllable Video Generation with Physical Scene Guidance](https://arxiv.org/abs/2611.39719v1)**  
  Authors: Conghan Yue, Yuanjie Chen, Songlin Fan, Yue Han, WeiYao Zhang, Chenchi Luo, Zhineng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39719v1.pdf)  
  Keywords: controllable, physical, physics, video diffusion, video generation  
- **[FACT: Feedback Attribution with Controlled Trajectories for Long-Horizon Artifact Agents](https://arxiv.org/abs/2611.39628v1)**  
  Authors: Lecheng Yan, Jianze Lin, Ben Pan, Ruizhe Li, Longyue Wang, Wenxi Li, Binwu Wang, Chenyang Lyu, Guanhua Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39628v1.pdf)  
  Keywords: action-conditioned, benchmark, video editing  

### Human & Character Animation

- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: autoregressive, avatar, controllable, distillation, dynamics, motion control, portrait animation, streaming, video diffusion  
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
- **[EgoGeneralist: Unifying Egocentric Action-Video Tasks through Video-Native Modeling](https://arxiv.org/abs/2611.08477v3)**  
  Authors: Yanlin Jin, Bowen Yang, Cheng Zhang, Yifan Yang, Zhe Li, Jianfei Cai, Kai Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.08477v3.pdf)  
  Keywords: action-conditioned, dynamics, human motion, video generation  

### Image-to-Video Generation

*Showing the latest 50 out of 74 papers*

- **[ClayBench: Evaluating Text-to-Clay-to-Video Generation](https://arxiv.org/abs/2611.40848v1)**  
  Authors: Hohin Kwan, Xianghao Kong, Songlin Yang, Xuyi Yang, Zeyu Zhang, Lvmin Zhang, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40848v1.pdf)  
  Keywords: benchmark, camera motion, i2v, image to video, image-to-video, layout, video generation  
- **[Memento: Long-Horizon Reasoning in Video Generation by Writing States into Pixels](https://arxiv.org/abs/2611.40215v1)**  
  Authors: Minghao Tian, Yifei Wang, Feng Wang, Chen Wei, Alan Yuille  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40215v1.pdf)  
  Keywords: image to video, image-to-video, physical, video generation  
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

### Long Video Generation

*Showing the latest 50 out of 232 papers*

- **[Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](https://arxiv.org/abs/2611.41909v1)**  
  Authors: Xu He, Runqi Wang, Hejia Chen, Jiaming Zhang, Haoxian Zhang, Songlin Tang, Changyuan Zheng, Yifan Xu, Minghong Cai, Liyang Chen, Yiran Qiao, Pengfei Wan, Zhiyong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41909v1.pdf)  
  Keywords: autoregressive, diffusion transformer, interactive, streaming, video diffusion, video generation, video synthesis  
- **[Semantic Delta Tokens for Autoregressive Video Generation](https://arxiv.org/abs/2611.40891v1)**  
  Authors: Liyu Jia, Mingyuan Zhang, Wang Lin, Weijia Wu, Xiaoyu He, Hanwang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40891v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion model, dynamics, physical, physics, video generation  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, autoregressive, denoising, distillation, driving, efficient, novel view, simulation, trajectory, video diffusion  
- **[StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation](https://arxiv.org/abs/2611.40451v1)**  
  Authors: Junwei Zhou, Yuyao Zhang, Yu-Wing Tai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40451v1.pdf)  
  Keywords: evaluation, interactive, long video, video generation  
- **[Pegas: Perceptually Guided Heuristics for Accelerating Diffusion-based Video Streaming](https://arxiv.org/abs/2611.40169v1)**  
  Authors: Henry Kam, Bingxuan Li, Colin Groth, Finley Torrens, Sai Qian Zhang, Qi Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40169v1.pdf)  
  Keywords: autoregressive, autoregressive video, denoising, streaming, streaming video generation, super-resolution, video diffusion, video generation  
- **[RefocusCraft: Unified Video Refocusing via CoC-Guided State Transitions](https://arxiv.org/abs/2611.39933v1)**  
  Authors: Jialiang Feng, Shengxin Liu, Yong Du, Shengfeng He, Yangyang Xu, Jun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39933v1.pdf)  
  Keywords: diffusion model, efficient, temporal consistency, video diffusion  
- **[Verify What Matters: Cost-Aware Long Video Generation with GIVER](https://arxiv.org/abs/2611.39307v1)**  
  Authors: Zinuo Zhang, Jian Yang, Xincan Wang, Yanchi Chen, Fanye Kong, Zhaoxin Fan, Xiaofeng Wang, Guan Huang, Borui Zhang, Zheng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39307v1.pdf)  
  Keywords: evaluation, human evaluation, long video, physical, physical plausibility, video generation  
- **[Taming Video Generative Models for One-Step Mask-Free Video Overlay Removal](https://arxiv.org/abs/2611.38788v1)**  
  Authors: Zijie Lou, Xiangwei Feng, Jifei Che, Xiaochao Qu, Luoqi Liu, Ting Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38788v1.pdf)  
  Keywords: temporal consistency  
- **[Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation](https://arxiv.org/abs/2611.37541v1)**  
  Authors: Zirui Lang, Xijun Wang, Wenbiao Zhao, Runzhong Qiao, Saining Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37541v1.pdf)  
  Keywords: autoregressive, autoregressive video, denoising, evaluation, video generation  
- **[Continuo: Ledger-Based Planning and Request-Space Evaluation for Ultra-Long-Form Video Generation](https://arxiv.org/abs/2611.37030v1)**  
  Authors: Ritwik Reddy Munagala, Sai Krishna Mendu, Mahesh KMB  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37030v1.pdf)  
  Keywords: evaluation, film, long-form, long-form video, video generation  

### Personalization & Customization

*Showing the latest 50 out of 132 papers*

- **[GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References](https://arxiv.org/abs/2611.41197v1)**  
  Authors: Xuan Wang, Song Wang, Bing Deng, Yiru Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41197v1.pdf)  
  Keywords: benchmark, evaluation, identity, video generation  
- **[VidSum-R1: Optimizing Video-to-Video Summarization with GRPO](https://arxiv.org/abs/2611.41138v1)**  
  Authors: Andreas Goulas, Evlampios Apostolidis, Vasileios Mezaris, Ioannis Patras  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41138v1.pdf)  
  Keywords: evaluation, style, video to video, video-to-video  
- **[Video models are in-context learners](https://arxiv.org/abs/2611.40122v1)**  
  Authors: Andreas Hochlehnert, Thaddäus Wiedemer, Paul Hayes, Thomas Kipf, Been Kim, Robert Geirhos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40122v1.pdf)  
  Keywords: few-shot  
- **[TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](https://arxiv.org/abs/2611.39940v1)**  
  Authors: Ziyi Yang, Yi-Hua Huang, Chirui Chang, Xiaojuan Qi, Guandao Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39940v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ingra14m.github.io/TSD-website)  
  Keywords: architecture, distillation, identity, interactive, trajectory, video diffusion, video generation  
- **[Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects?](https://arxiv.org/abs/2611.38456v1)**  
  Authors: Zun Wang, Kenan Deng, Daniel Blackburn, Linlin Lu, Junbang Liang, Yu Lou, Mohit Bansal, Shan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38456v1.pdf)  
  Keywords: dynamics, evaluation, flow matching, identity, subject-driven, video generation  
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

### Physical Understanding

*Showing the latest 50 out of 277 papers*

- **[Blur2Dynamics: Adapting Video Encoders to Infer Latent-Video Features from a Single Blurred Image](https://arxiv.org/abs/2611.41561v1)**  
  Authors: Harshana Weligampola, Tharindu Wickramasinghe, Yu Yuan, Stanley H. Chan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41561v1.pdf)  
  Keywords: dynamics, latent video, video generation  
- **[Semantic Delta Tokens for Autoregressive Video Generation](https://arxiv.org/abs/2611.40891v1)**  
  Authors: Liyu Jia, Mingyuan Zhang, Wang Lin, Weijia Wu, Xiaoyu He, Hanwang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40891v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion model, dynamics, physical, physics, video generation  
- **[PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807v1)**  
  Authors: Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu, Tiantian Geng, Chenye Wang, Yuyao Zhang, Sirui Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40807v1.pdf)  
  Keywords: acceleration, embodied, evaluation, physical, physical consistency, physics, video generation  
- **[Memento: Long-Horizon Reasoning in Video Generation by Writing States into Pixels](https://arxiv.org/abs/2611.40215v1)**  
  Authors: Minghao Tian, Yifei Wang, Feng Wang, Chen Wei, Alan Yuille  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40215v1.pdf)  
  Keywords: image to video, image-to-video, physical, video generation  
- **[SCENARIO: Physically Controllable Video Generation with Physical Scene Guidance](https://arxiv.org/abs/2611.39719v1)**  
  Authors: Conghan Yue, Yuanjie Chen, Songlin Fan, Yue Han, WeiYao Zhang, Chenchi Luo, Zhineng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39719v1.pdf)  
  Keywords: controllable, physical, physics, video diffusion, video generation  
- **[Verify What Matters: Cost-Aware Long Video Generation with GIVER](https://arxiv.org/abs/2611.39307v1)**  
  Authors: Zinuo Zhang, Jian Yang, Xincan Wang, Yanchi Chen, Fanye Kong, Zhaoxin Fan, Xiaofeng Wang, Guan Huang, Borui Zhang, Zheng Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39307v1.pdf)  
  Keywords: evaluation, human evaluation, long video, physical, physical plausibility, video generation  
- **[VEDIT-Bench: A Unified Benchmark for Evaluating Coding Agents on Programmatic Video Editing from Undescribed Instructions](https://arxiv.org/abs/2611.38660v1)**  
  Authors: Haoyu Yao, Chenguo Lin, Yike Xiang, Ruize Du, Fengyuan Ran, Qingmiao Hu, Xuesong Duan, Yadong Mu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38660v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://haoyuyao.github.io/VEDIT-Bench)  
  Keywords: benchmark, controllable, dynamics, interactive, video editing  
- **[Dreaming in Distribution: Understanding the Out-of-Distribution Capabilities of Video Generation Models](https://arxiv.org/abs/2611.38491v1)**  
  Authors: Rohith Peddi, Shravan Shanmugam, Likhitha Pallapothula, Ayush Shrivastava, Parag Singla, Vibhav Gogate  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38491v1.pdf)  
  Keywords: denoising, dynamics, evaluation, physical, trajectory, video generation  
- **[Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects?](https://arxiv.org/abs/2611.38456v1)**  
  Authors: Zun Wang, Kenan Deng, Daniel Blackburn, Linlin Lu, Junbang Liang, Yu Lou, Mohit Bansal, Shan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38456v1.pdf)  
  Keywords: dynamics, evaluation, flow matching, identity, subject-driven, video generation  
- **[VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation](https://arxiv.org/abs/2611.38151v1)**  
  Authors: Cheng Chen, Yi Tan, Tianrun Chen, Qi Guo, Xinyao Liao, Deyi Ji, Qi Zhu, Lanyun Zhu, Keyu Wen, Zhenshan Tan, Guosheng Lin, Fayao Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38151v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://steller-chen.github.io/VideoRSI)  
  Keywords: physics, video generation  

### Surveys & Benchmarks

*Showing the latest 50 out of 316 papers*

- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: benchmark, controllable, diffusion transformer, efficient, embodied, robotics, video diffusion, world model  
- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: benchmark, camera control, camera trajectory, motion control, trajectory, video generation, video to video, video-to-video  
- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**  
  Authors: Zhenghan Chen, Zekai Shao, Leting Cheng, Xin Lin, Siming Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41298v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://avcodeedit.github.io)  
  Keywords: benchmark, evaluation, joint audio-video, video editing, video generation  
- **[GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References](https://arxiv.org/abs/2611.41197v1)**  
  Authors: Xuan Wang, Song Wang, Bing Deng, Yiru Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41197v1.pdf)  
  Keywords: benchmark, evaluation, identity, video generation  
- **[Training-free steering of video diffusion models for functional object interaction](https://arxiv.org/abs/2611.41195v1)**  
  Authors: Jaime Corsetti, Francesco Giuliari, Davide Boscaini, Fabio Poiesi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41195v1.pdf)  
  Keywords: benchmark, denoising, video diffusion  
- **[VidSum-R1: Optimizing Video-to-Video Summarization with GRPO](https://arxiv.org/abs/2611.41138v1)**  
  Authors: Andreas Goulas, Evlampios Apostolidis, Vasileios Mezaris, Ioannis Patras  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41138v1.pdf)  
  Keywords: evaluation, style, video to video, video-to-video  
- **[ClayBench: Evaluating Text-to-Clay-to-Video Generation](https://arxiv.org/abs/2611.40848v1)**  
  Authors: Hohin Kwan, Xianghao Kong, Songlin Yang, Xuyi Yang, Zeyu Zhang, Lvmin Zhang, Anyi Rao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40848v1.pdf)  
  Keywords: benchmark, camera motion, i2v, image to video, image-to-video, layout, video generation  
- **[PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807v1)**  
  Authors: Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu, Tiantian Geng, Chenye Wang, Yuyao Zhang, Sirui Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40807v1.pdf)  
  Keywords: acceleration, embodied, evaluation, physical, physical consistency, physics, video generation  
- **[StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation](https://arxiv.org/abs/2611.40451v1)**  
  Authors: Junwei Zhou, Yuyao Zhang, Yu-Wing Tai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40451v1.pdf)  
  Keywords: evaluation, interactive, long video, video generation  
- **[CineCoder: Training Visual Coding Agents via Agentic RL for Consistent Multi-Shot Video Generation](https://arxiv.org/abs/2611.39699v1)**  
  Authors: Zexuan Yan, Yue Ma, Linfeng Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39699v1.pdf)  
  Keywords: benchmark, dit, interactive, video diffusion, video generation, video synthesis  

### Text-to-Video Generation

*Showing the latest 50 out of 113 papers*

- **[Will It Render? Learned Attention Steering for Object Presence in Text-to-Video](https://arxiv.org/abs/2611.40949v1)**  
  Authors: Ben Fishman, Dvir Samuel, Gal Chechik, Idan Schwartz  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40949v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://benf22.github.io/will-it-render)  
  Keywords: text to video, text-to-video, video diffusion  
- **[Count Once, Carry Through: A Training-Free Framework for Numerically Aligned Text-to-Video Generation](https://arxiv.org/abs/2611.39442v1)**  
  Authors: HaoYuan Ma, Haoxiang Zhao, Tianqin Zhu, Pinyue Hao, Li Zhang, Jie Gao, Zhiyuan Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39442v1.pdf)  
  Keywords: denoising, evaluation, layout, text to video, text-to-video, video diffusion, video generation  
- **[LLM Is a Good Conditioner: End-to-End Sign Language Video Generation with VQ-Diffusion](https://arxiv.org/abs/2611.39377v1)**  
  Authors: Xiao Liu, Shiwei Gan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39377v1.pdf)  
  Keywords: diffusion model, text to video, text-to-video, video generation  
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

### Video Editing

*Showing the latest 50 out of 88 papers*

- **[Anchor the Man, Move the Camera](https://arxiv.org/abs/2611.41760v1)**  
  Authors: Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41760v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://kytttt.github.io/AnchorMan)  
  Keywords: benchmark, camera control, camera trajectory, motion control, trajectory, video generation, video to video, video-to-video  
- **[Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple](https://arxiv.org/abs/2611.41728v1)**  
  Authors: Yujia Hu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41728v1.pdf) | [![GitHub](https://img.shields.io/github/stars/YujiaHu1109/DAJA?style=social)](https://github.com/YujiaHu1109/DAJA)  
  Keywords: audio-video generation, instruction-guided, sound, video editing, video generation  
- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**  
  Authors: Zhenghan Chen, Zekai Shao, Leting Cheng, Xin Lin, Siming Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41298v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://avcodeedit.github.io)  
  Keywords: benchmark, evaluation, joint audio-video, video editing, video generation  
- **[VidSum-R1: Optimizing Video-to-Video Summarization with GRPO](https://arxiv.org/abs/2611.41138v1)**  
  Authors: Andreas Goulas, Evlampios Apostolidis, Vasileios Mezaris, Ioannis Patras  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41138v1.pdf)  
  Keywords: evaluation, style, video to video, video-to-video  
- **[VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer](https://arxiv.org/abs/2611.40463v1)**  
  Authors: Ziyang Song, Ran Zhang, Jinxu Xiang, Alan Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40463v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://szy-young.github.io/vmedit)  
  Keywords: motion editing, video editing, video generation  
- **[FACT: Feedback Attribution with Controlled Trajectories for Long-Horizon Artifact Agents](https://arxiv.org/abs/2611.39628v1)**  
  Authors: Lecheng Yan, Jianze Lin, Ben Pan, Ruizhe Li, Longyue Wang, Wenxi Li, Binwu Wang, Chenyang Lyu, Guanhua Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39628v1.pdf)  
  Keywords: action-conditioned, benchmark, video editing  
- **[Video Harness: Evidence-Constrained Video Editing with Agentic Search](https://arxiv.org/abs/2611.39366v1)**  
  Authors: Zhiteng Zheng, Xiangyu Yue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39366v1.pdf)  
  Keywords: video editing  
- **[VEDIT-Bench: A Unified Benchmark for Evaluating Coding Agents on Programmatic Video Editing from Undescribed Instructions](https://arxiv.org/abs/2611.38660v1)**  
  Authors: Haoyu Yao, Chenguo Lin, Yike Xiang, Ruize Du, Fengyuan Ran, Qingmiao Hu, Xuesong Duan, Yadong Mu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38660v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://haoyuyao.github.io/VEDIT-Bench)  
  Keywords: benchmark, controllable, dynamics, interactive, video editing  
- **[Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582v1)**  
  Authors: Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai, Enkelejda Kasneci  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37582v1.pdf)  
  Keywords: benchmark, diffusion transformer, evaluation, identity, video diffusion, video diffusion transformer, video editing  
- **[InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing](https://arxiv.org/abs/2611.36998v1)**  
  Authors: Zhengtong Zhu, Wenjie Dong, Zhi Xu, He Wang, Yudong Zhu, Xin Ouyang, Chen Zhu, Jiaqing Fan, Liwei Qian, Xin Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36998v1.pdf)  
  Keywords: benchmark, efficient, instruction-guided, video editing  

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

*Showing the latest 50 out of 177 papers*

- **[Training-free steering of video diffusion models for functional object interaction](https://arxiv.org/abs/2611.41195v1)**  
  Authors: Jaime Corsetti, Francesco Giuliari, Davide Boscaini, Fabio Poiesi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41195v1.pdf)  
  Keywords: benchmark, denoising, video diffusion  
- **[KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control](https://arxiv.org/abs/2611.40827v1)**  
  Authors: Mo Song, Sen Dong, Ruiliang Zhou, Zhijie Yang, Yan Wang, Yuanzhe Li, Qinqin Chen, Jingyu Xin, Kang He, Chengru Song, Hayden Kwok-Hay So  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40827v1.pdf)  
  Keywords: denoising, efficient, video generation  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, autoregressive, denoising, distillation, driving, efficient, novel view, simulation, trajectory, video diffusion  
- **[Pegas: Perceptually Guided Heuristics for Accelerating Diffusion-based Video Streaming](https://arxiv.org/abs/2611.40169v1)**  
  Authors: Henry Kam, Bingxuan Li, Colin Groth, Finley Torrens, Sai Qian Zhang, Qi Sun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40169v1.pdf)  
  Keywords: autoregressive, autoregressive video, denoising, streaming, streaming video generation, super-resolution, video diffusion, video generation  
- **[Count Once, Carry Through: A Training-Free Framework for Numerically Aligned Text-to-Video Generation](https://arxiv.org/abs/2611.39442v1)**  
  Authors: HaoYuan Ma, Haoxiang Zhao, Tianqin Zhu, Pinyue Hao, Li Zhang, Jie Gao, Zhiyuan Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39442v1.pdf)  
  Keywords: denoising, evaluation, layout, text to video, text-to-video, video diffusion, video generation  
- **[Dreaming in Distribution: Understanding the Out-of-Distribution Capabilities of Video Generation Models](https://arxiv.org/abs/2611.38491v1)**  
  Authors: Rohith Peddi, Shravan Shanmugam, Likhitha Pallapothula, Ayush Shrivastava, Parag Singla, Vibhav Gogate  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38491v1.pdf)  
  Keywords: denoising, dynamics, evaluation, physical, trajectory, video generation  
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

### World Models & Simulation

*Showing the latest 50 out of 247 papers*

- **[Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](https://arxiv.org/abs/2611.41909v1)**  
  Authors: Xu He, Runqi Wang, Hejia Chen, Jiaming Zhang, Haoxian Zhang, Songlin Tang, Changyuan Zheng, Yifan Xu, Minghong Cai, Liyang Chen, Yiran Qiao, Pengfei Wan, Zhiyong Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41909v1.pdf)  
  Keywords: autoregressive, diffusion transformer, interactive, streaming, video diffusion, video generation, video synthesis  
- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903v1)**  
  Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41903v1.pdf)  
  Keywords: benchmark, controllable, diffusion transformer, efficient, embodied, robotics, video diffusion, world model  
- **[Reading Uncertainty from Frozen World Models for Visual Planning](https://arxiv.org/abs/2611.41027v1)**  
  Authors: Shicheng Yin, Hao Li, Kaixuan Yin, Yang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41027v1.pdf)  
  Keywords: visual world model, world model  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v1)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Congyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v1.pdf)  
  Keywords: autonomous driving, autoregressive, denoising, distillation, driving, efficient, novel view, simulation, trajectory, video diffusion  
- **[StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation](https://arxiv.org/abs/2611.40451v1)**  
  Authors: Junwei Zhou, Yuyao Zhang, Yu-Wing Tai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40451v1.pdf)  
  Keywords: evaluation, interactive, long video, video generation  
- **[TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](https://arxiv.org/abs/2611.39940v1)**  
  Authors: Ziyi Yang, Yi-Hua Huang, Chirui Chang, Xiaojuan Qi, Guandao Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39940v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ingra14m.github.io/TSD-website)  
  Keywords: architecture, distillation, identity, interactive, trajectory, video diffusion, video generation  
- **[From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling](https://arxiv.org/abs/2611.39936v1)**  
  Authors: Haoran Shi, Zhixin Wu, Chenxi Zheng, Cheng Xu, Qiang Huang, Shengfeng He, Yangyang Xu, Jun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39936v1.pdf)  
  Keywords: action-conditioned, distillation, robot learning, simulation, video generation, video synthesis, world model  
- **[CineCoder: Training Visual Coding Agents via Agentic RL for Consistent Multi-Shot Video Generation](https://arxiv.org/abs/2611.39699v1)**  
  Authors: Zexuan Yan, Yue Ma, Linfeng Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39699v1.pdf)  
  Keywords: benchmark, dit, interactive, video diffusion, video generation, video synthesis  
- **[FACT: Feedback Attribution with Controlled Trajectories for Long-Horizon Artifact Agents](https://arxiv.org/abs/2611.39628v1)**  
  Authors: Lecheng Yan, Jianze Lin, Ben Pan, Ruizhe Li, Longyue Wang, Wenxi Li, Binwu Wang, Chenyang Lyu, Guanhua Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.39628v1.pdf)  
  Keywords: action-conditioned, benchmark, video editing  
- **[LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture](https://arxiv.org/abs/2611.38945v1)**  
  Authors: Jiasong Feng, Chen Liu, Zhanjie Zhang, Yimeng Li, Mofan Zhou, Kun Zhan, Qilong Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.38945v1.pdf)  
  Keywords: architecture, autonomous driving, benchmark, driving, efficient, evaluation, video generation, world model  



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
