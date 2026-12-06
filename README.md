# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-video-diffusions/)**: an interactive paper map, monthly trends, topic network, co-author network and author rankings of every tracked paper.

> Last Update: 2026-12-06 06:03:19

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

- [3D-aware Video Generation](#3d-aware-video-generation) (51 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (183 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (379 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (42 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (321 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (44 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (78 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (231 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (120 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (277 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (312 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (116 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (83 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (25 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (179 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (257 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

*Showing the latest 50 out of 51 papers*

- **[Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207v1)**  
  Authors: Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06207v1.pdf)  
  Keywords: architecture, camera control, novel view, trajectory, video diffusion  
- **[The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](https://arxiv.org/abs/2612.05956v1)**  
  Authors: Tuan Van Vo, Anamika J H, Ian Reid  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05956v1.pdf)  
  Keywords: action-conditioned, novel view, physics, video world model, world model  
- **[VideoSGR: Joint Semantic-Geometric Reinforcement for 3D-Consistent Video Generation](https://arxiv.org/abs/2612.03521v1)**  
  Authors: Puxin Yan, Hui-Ze Tan, Tianxin Huang, Heiteur Li, Xinjie Wang, Zhizhong Su, Wei Sui, Liu Liu, Shenghua Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03521v1.pdf)  
  Keywords: 3d consistent, camera motion, video generation  
- **[GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis](https://arxiv.org/abs/2612.03356v1)**  
  Authors: Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03356v1.pdf)  
  Keywords: benchmark, dit, novel view, video diffusion  
- **[GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524v1)**  
  Authors: Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41524v1.pdf)  
  Keywords: driving, efficient, flow matching, multi-view video, multi-view video generation, video generation  
- **[DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://arxiv.org/abs/2611.40556v3)**  
  Authors: Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Tongyi Cao, Yuan Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40556v3.pdf)  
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
- **[RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation](https://arxiv.org/abs/2611.36418v3)**  
  Authors: Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma, Jianxin Sun, Yifan Sun, Qinfan Zhang, Han Dong, Jin Xu, Zhiheng Liu, Chen Sun, Yong Dai, Bing Su, Xiaozhu Ju  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.36418v3.pdf)  
  Keywords: dynamics, multi-view video, multi-view video generation, physics, simulation, trajectory, video generation  

### Applications

*Showing the latest 50 out of 183 papers*

- **[One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit](https://arxiv.org/abs/2612.05638v1)**  
  Authors: Haoxuan Jia, Yang Liu, Yingguang Yang, Feiyu Han, Shang Luo, Kefu Xu, Congjing Ran, Bin Chong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05638v1.pdf)  
  Keywords: embodied, video generation  
- **[PRProducer: Automated Video Creation with a Human-Like Creative Workflow](https://arxiv.org/abs/2612.05608v1)**  
  Authors: Tingshu Mou, Jiayu Li, Xincheng Shuai, Wei Cheng, Yixiao Fang, Xianfang Zeng, Yuchen Zhang, Yiying Yang, Tiehua Zhang, Gang Yu, Xingjun Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05608v1.pdf)  
  Keywords: advertising, creative, video generation  
- **[RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine](https://arxiv.org/abs/2612.05501v1)**  
  Authors: Merav Keidar, Tzofi Klinghoffer, Tomer Borreda, Or Litany  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05501v1.pdf)  
  Keywords: diffusion model, driving, trajectory, video diffusion, video generation  
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://arxiv.org/abs/2612.05429v1)**  
  Authors: Jintao Zhang, Kai Jiang, Jintao Chen, Deyuan Liu, Yaole Wang, Xu Wang, Jungang Li, Zinan Guo, Qi Jia, Kunyan Dai, Xiaohang Wang, Yangshuai Liu, Haopeng Jin, Jingjiang Zhou, Zikun Dai, Zhanqiang Zhang, Huimei Wu, Shuyue Xiong, Baijun Song, Xuanyi Liu, Siyu Tao, Haoxu Wang, Ran Li, Dechuang Chen, Yuji Wang, Mang Ning, Chengyang Ye, Lei Zhao, Min Zhao, Hongzhou Zhu, Hengkai Tan, Zeyuan Wang, Chendong Xiang, Kaiwen Zheng, Zhijie Deng, Fan Bao, Jianfei Chen, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05429v1.pdf) | [![GitHub](https://img.shields.io/github/stars/shengshu-ai/Vidu-S3?style=social)](https://github.com/shengshu-ai/Vidu-S3) | [![Project](https://img.shields.io/badge/-Project-blue)](https://huggingface.co/GensPI/Vidu-S3)) | [![HuggingFace](https://img.shields.io/badge/-HuggingFace-yellow)](https://huggingface.co/GensPI/Vidu-S3)  
  Keywords: avatar, game, streaming, style, video editing  
- **[EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos](https://arxiv.org/abs/2612.05088v1)**  
  Authors: Gen Li, Jian Wang, Chengan He, Taein Kwon, Federica Bogo, Siyu Tang, Javier Romero  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05088v1.pdf)  
  Keywords: camera control, camera motion, diffusion model, embodied, layout, video diffusion, video generation  
- **[Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759v1)**  
  Authors: Guoxi Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04759v1.pdf)  
  Keywords: denoising, game, interactive, layout, streaming, video diffusion  
- **[DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory](https://arxiv.org/abs/2612.04169v1)**  
  Authors: Min-Seop Kwak, Hyelin Nam, Yunhao Luo, Praveen Abbaraju, Subrata Kumar Kundu, Seungryong Kim, Jeong Joon Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04169v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minseop-kwak.github.io/DriveBlox)  
  Keywords: controllable, diffusion model, driving, identity, layout, motion control, trajectory, video diffusion, video generation  
- **[DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708v1)**  
  Authors: Tianle Chen, Yizao Tang, Junhao Wang, Suzhe Xu, Yiyang Tian, Qiyu Dai, Mengyu Chu, Pengshuai Wang, Baoquan Chen, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03708v1.pdf)  
  Keywords: autonomous driving, autoregressive, autoregressive video, controllable, diffusion model, distillation, driving, evaluation, interactive, simulation, video diffusion, video generation, video synthesis, world model  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: benchmark, diffusion transformer, dit, evaluation, film, multi-modal, text to video, text-to-video, video diffusion, video diffusion transformer, video editing  
- **[CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models](https://arxiv.org/abs/2612.03058v1)**  
  Authors: Kensuke Nakamura, Wenhao Ding, Ran Tian, Apoorva Sharma, Karen Leung, Boris Ivanovic, Marco Pavone, Andrea Bajcsy, Sushant Veer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03058v1.pdf)  
  Keywords: autonomous driving, driving, evaluation, physics, simulation, video world model, world model  

### Architecture & Efficiency

*Showing the latest 50 out of 379 papers*

- **[Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)**  
  Authors: Jerry Xiong, Ying Shen, Ismini Lourentzou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06312v1.pdf)  
  Keywords: architecture, autoregressive, autoregressive video, diffusion model, efficient, video diffusion, world model  
- **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310v1)**  
  Authors: Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06310v1.pdf)  
  Keywords: acceleration, denoising, efficient, video editing, video generation  
- **[DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator](https://arxiv.org/abs/2612.06298v1)**  
  Authors: Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06298v1.pdf)  
  Keywords: diffusion model, distillation, dynamics, interactive, video diffusion, video generation  
- **[Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207v1)**  
  Authors: Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06207v1.pdf)  
  Keywords: architecture, camera control, novel view, trajectory, video diffusion  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion distillation, distillation, dynamics, streaming, text to video, text-to-video, trajectory, video diffusion  
- **[Efficient Generative Video Compression with Causal Latent Modeling](https://arxiv.org/abs/2612.05520v1)**  
  Authors: Chuqin Zhou, Xiaoyue Ling, Yunuo Chen, Yongqi Zhai, Jing Wang, Guo Lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05520v1.pdf)  
  Keywords: efficient, video tokenizer  
- **[Semantic Token Ordering for Faithful Video Diffusion Acceleration](https://arxiv.org/abs/2612.05158v1)**  
  Authors: Qinfeng Xiao, Chenhan Jiang, Hui Liu, Bo Yang, Kit-lun Yick, Fabio Poiesi, Guofeng Mei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05158v1.pdf)  
  Keywords: acceleration, sparse attention, video diffusion  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: acceleration, denoising, sparse attention, t2v, trajectory, video diffusion  
- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion model, distillation, image to video, image-to-video, text to video, text-to-video, video diffusion, video generation  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: acceleration, action-conditioned, benchmark, denoising, dynamics, physical, point trajectory, trajectory, video diffusion  

### Audio & Multi-modal

- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: acceleration, audio-visual generation, camera trajectory, denoising, diffusion model, dit, sound, sparse attention, streaming, trajectory, video generation  
- **[DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](https://arxiv.org/abs/2612.03900v1)**  
  Authors: Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03900v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zhenglin-cheng.com/diffusion_pond)  
  Keywords: autoregressive, autoregressive video, distillation, joint audio-video, text to video, text-to-video  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: benchmark, diffusion transformer, dit, evaluation, film, multi-modal, text to video, text-to-video, video diffusion, video diffusion transformer, video editing  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: audio-driven, audio-driven avatar, avatar, benchmark, body motion, denoising, keyframe, talking avatar, video generation  
- **[GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation](https://arxiv.org/abs/2612.01798v2)**  
  Authors: Yijun Liu, Zeyue Xue, Yanwen Ma, Xiaoxiao Ma, Junhao Zhuang, Jiaqi Shi, Yuming Li, Zijian Lin, Shijia Ge, Xuying Zhang, Haoran Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01798v2.pdf)  
  Keywords: audio-video generation, evaluation, human evaluation, identity, video generation  
- **[GRAVITY: Physically Grounded Audio-Visual Object Removal](https://arxiv.org/abs/2612.00215v1)**  
  Authors: Zijun Cui, Weiguo Pian, Kai Wang, Saksham Singh Kushwaha, Sayan Nag, Qi Chen, Kuldeep Kulkarni, Yapeng Tian  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00215v1.pdf)  
  Keywords: diffusion model, joint audio-video, simulation, sound, video diffusion  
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
- **[ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment](https://arxiv.org/abs/2611.37688v3)**  
  Authors: Hamza Farach, Renaud Vandeghen, Fida Mohammad Thoker, Bernard Ghanem, Anthony Cioppa  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.37688v3.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://uliege-viulab.github.io/vifclip)  
  Keywords: multi-modal, text to video, text-to-video  

### Controllable Generation

*Showing the latest 50 out of 321 papers*

- **[Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207v1)**  
  Authors: Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06207v1.pdf)  
  Keywords: architecture, camera control, novel view, trajectory, video diffusion  
- **[The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](https://arxiv.org/abs/2612.05956v1)**  
  Authors: Tuan Van Vo, Anamika J H, Ian Reid  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05956v1.pdf)  
  Keywords: action-conditioned, novel view, physics, video world model, world model  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion distillation, distillation, dynamics, streaming, text to video, text-to-video, trajectory, video diffusion  
- **[RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine](https://arxiv.org/abs/2612.05501v1)**  
  Authors: Merav Keidar, Tzofi Klinghoffer, Tomer Borreda, Or Litany  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05501v1.pdf)  
  Keywords: diffusion model, driving, trajectory, video diffusion, video generation  
- **[EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos](https://arxiv.org/abs/2612.05088v1)**  
  Authors: Gen Li, Jian Wang, Chengan He, Taein Kwon, Federica Bogo, Siyu Tang, Javier Romero  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05088v1.pdf)  
  Keywords: camera control, camera motion, diffusion model, embodied, layout, video diffusion, video generation  
- **[Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086v1)**  
  Authors: Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon, Hyunwook Choi, Junho Kim, Jong Chul Ye, Sujung Kim, Jin-Hwa Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05086v1.pdf)  
  Keywords: camera control, camera motion, dynamics, simulation, video editing, world model, world simulator  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: acceleration, denoising, sparse attention, t2v, trajectory, video diffusion  
- **[Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759v1)**  
  Authors: Guoxi Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04759v1.pdf)  
  Keywords: denoising, game, interactive, layout, streaming, video diffusion  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: acceleration, action-conditioned, benchmark, denoising, dynamics, physical, point trajectory, trajectory, video diffusion  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: acceleration, audio-visual generation, camera trajectory, denoising, diffusion model, dit, sound, sparse attention, streaming, trajectory, video generation  

### Human & Character Animation

- **[More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions](https://arxiv.org/abs/2612.05906v1)**  
  Authors: Prajwal Gatti, Simon Jenni, Fabian Caba Heilbron, Dima Damen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05906v1.pdf)  
  Keywords: benchmark, denoising, motion transfer, video generation  
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://arxiv.org/abs/2612.05429v1)**  
  Authors: Jintao Zhang, Kai Jiang, Jintao Chen, Deyuan Liu, Yaole Wang, Xu Wang, Jungang Li, Zinan Guo, Qi Jia, Kunyan Dai, Xiaohang Wang, Yangshuai Liu, Haopeng Jin, Jingjiang Zhou, Zikun Dai, Zhanqiang Zhang, Huimei Wu, Shuyue Xiong, Baijun Song, Xuanyi Liu, Siyu Tao, Haoxu Wang, Ran Li, Dechuang Chen, Yuji Wang, Mang Ning, Chengyang Ye, Lei Zhao, Min Zhao, Hongzhou Zhu, Hengkai Tan, Zeyuan Wang, Chendong Xiang, Kaiwen Zheng, Zhijie Deng, Fan Bao, Jianfei Chen, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05429v1.pdf) | [![GitHub](https://img.shields.io/github/stars/shengshu-ai/Vidu-S3?style=social)](https://github.com/shengshu-ai/Vidu-S3) | [![Project](https://img.shields.io/badge/-Project-blue)](https://huggingface.co/GensPI/Vidu-S3)) | [![HuggingFace](https://img.shields.io/badge/-HuggingFace-yellow)](https://huggingface.co/GensPI/Vidu-S3)  
  Keywords: avatar, game, streaming, style, video editing  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: benchmark, dynamics, human motion, i2v, image to video, image-to-video, physical, physical simulation, physics, simulation, video generation  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: audio-driven, audio-driven avatar, avatar, benchmark, body motion, denoising, keyframe, talking avatar, video generation  
- **[RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos](https://arxiv.org/abs/2612.03019v1)**  
  Authors: Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03019v1.pdf)  
  Keywords: body motion, camera trajectory, trajectory, video diffusion, world model  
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

### Image-to-Video Generation

*Showing the latest 50 out of 78 papers*

- **[LayersAsFrames: Image Layer Decomposition as Video Generation](https://arxiv.org/abs/2612.06004v1)**  
  Authors: Raghudeep Gadde, Manushree Vasu, Varun Jampani, Deepti Ghadiyaram  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06004v1.pdf)  
  Keywords: i2v, image to video, image-to-video, video generation  
- **[Leave Traces Wherever It Goes: Localized Watermark Recovery for Image-to-Video Generation](https://arxiv.org/abs/2612.05475v1)**  
  Authors: Yu-Feng Chen, Wei-Han Chen, Chun-Shien Lu, Jun-Cheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05475v1.pdf)  
  Keywords: i2v, image to video, image-to-video, video generation  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: benchmark, dynamics, human motion, i2v, image to video, image-to-video, physical, physical simulation, physics, simulation, video generation  
- **[What to Cache for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.04959v1)**  
  Authors: Yishan Huang, Xiaoxi Liang, Haonan An, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04959v1.pdf)  
  Keywords: autoregressive, autoregressive video, image to video, image-to-video, text to video, text-to-video, video generation  
- **[Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354v1)**  
  Authors: Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04354v1.pdf)  
  Keywords: diffusion model, dynamics, evaluation, human evaluation, image to video, image-to-video, video diffusion, video generation  
- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion model, distillation, image to video, image-to-video, text to video, text-to-video, video diffusion, video generation  
- **[Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation](https://arxiv.org/abs/2612.01465v2)**  
  Authors: Hohei Chan, Mingxuan Zhu, Shiyuan Liu, Yuanxing Zhang, Mengchen Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01465v2.pdf)  
  Keywords: i2v, t2v, video generation  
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

### Long Video Generation

*Showing the latest 50 out of 231 papers*

- **[Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)**  
  Authors: Jerry Xiong, Ying Shen, Ismini Lourentzou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06312v1.pdf)  
  Keywords: architecture, autoregressive, autoregressive video, diffusion model, efficient, video diffusion, world model  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion distillation, distillation, dynamics, streaming, text to video, text-to-video, trajectory, video diffusion  
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://arxiv.org/abs/2612.05429v1)**  
  Authors: Jintao Zhang, Kai Jiang, Jintao Chen, Deyuan Liu, Yaole Wang, Xu Wang, Jungang Li, Zinan Guo, Qi Jia, Kunyan Dai, Xiaohang Wang, Yangshuai Liu, Haopeng Jin, Jingjiang Zhou, Zikun Dai, Zhanqiang Zhang, Huimei Wu, Shuyue Xiong, Baijun Song, Xuanyi Liu, Siyu Tao, Haoxu Wang, Ran Li, Dechuang Chen, Yuji Wang, Mang Ning, Chengyang Ye, Lei Zhao, Min Zhao, Hongzhou Zhu, Hengkai Tan, Zeyuan Wang, Chendong Xiang, Kaiwen Zheng, Zhijie Deng, Fan Bao, Jianfei Chen, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05429v1.pdf) | [![GitHub](https://img.shields.io/github/stars/shengshu-ai/Vidu-S3?style=social)](https://github.com/shengshu-ai/Vidu-S3) | [![Project](https://img.shields.io/badge/-Project-blue)](https://huggingface.co/GensPI/Vidu-S3)) | [![HuggingFace](https://img.shields.io/badge/-HuggingFace-yellow)](https://huggingface.co/GensPI/Vidu-S3)  
  Keywords: avatar, game, streaming, style, video editing  
- **[What to Cache for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.04959v1)**  
  Authors: Yishan Huang, Xiaoxi Liang, Haonan An, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04959v1.pdf)  
  Keywords: autoregressive, autoregressive video, image to video, image-to-video, text to video, text-to-video, video generation  
- **[Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759v1)**  
  Authors: Guoxi Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04759v1.pdf)  
  Keywords: denoising, game, interactive, layout, streaming, video diffusion  
- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion model, distillation, image to video, image-to-video, text to video, text-to-video, video diffusion, video generation  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: acceleration, audio-visual generation, camera trajectory, denoising, diffusion model, dit, sound, sparse attention, streaming, trajectory, video generation  
- **[Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174v1)**  
  Authors: Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Gordon Wetzstein, Iro Armeni, Shalini De Mello, Alex Trevithick  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04174v1.pdf)  
  Keywords: benchmark, long video, video generation  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: dynamics, simulation, temporal consistency, video generation, video prediction, world model  
- **[DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](https://arxiv.org/abs/2612.03900v1)**  
  Authors: Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03900v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zhenglin-cheng.com/diffusion_pond)  
  Keywords: autoregressive, autoregressive video, distillation, joint audio-video, text to video, text-to-video  

### Personalization & Customization

*Showing the latest 50 out of 120 papers*

- **[Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation](https://arxiv.org/abs/2612.05610v1)**  
  Authors: Roy Velich, Gal Yona, Noam Rotstein, Daniel Cremers, Thomas Dagès, Hila Chefer, Ron Kimmel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05610v1.pdf)  
  Keywords: benchmark, identity, video generation  
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://arxiv.org/abs/2612.05429v1)**  
  Authors: Jintao Zhang, Kai Jiang, Jintao Chen, Deyuan Liu, Yaole Wang, Xu Wang, Jungang Li, Zinan Guo, Qi Jia, Kunyan Dai, Xiaohang Wang, Yangshuai Liu, Haopeng Jin, Jingjiang Zhou, Zikun Dai, Zhanqiang Zhang, Huimei Wu, Shuyue Xiong, Baijun Song, Xuanyi Liu, Siyu Tao, Haoxu Wang, Ran Li, Dechuang Chen, Yuji Wang, Mang Ning, Chengyang Ye, Lei Zhao, Min Zhao, Hongzhou Zhu, Hengkai Tan, Zeyuan Wang, Chendong Xiang, Kaiwen Zheng, Zhijie Deng, Fan Bao, Jianfei Chen, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05429v1.pdf) | [![GitHub](https://img.shields.io/github/stars/shengshu-ai/Vidu-S3?style=social)](https://github.com/shengshu-ai/Vidu-S3) | [![Project](https://img.shields.io/badge/-Project-blue)](https://huggingface.co/GensPI/Vidu-S3)) | [![HuggingFace](https://img.shields.io/badge/-HuggingFace-yellow)](https://huggingface.co/GensPI/Vidu-S3)  
  Keywords: avatar, game, streaming, style, video editing  
- **[Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)**  
  Authors: Yujiao Shen, Yitian Hu, Linfan Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04244v1.pdf)  
  Keywords: benchmark, identity, video generation  
- **[DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory](https://arxiv.org/abs/2612.04169v1)**  
  Authors: Min-Seop Kwak, Hyelin Nam, Yunhao Luo, Praveen Abbaraju, Subrata Kumar Kundu, Seungryong Kim, Jeong Joon Park  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04169v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://minseop-kwak.github.io/DriveBlox)  
  Keywords: controllable, diffusion model, driving, identity, layout, motion control, trajectory, video diffusion, video generation  
- **[GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation](https://arxiv.org/abs/2612.01798v2)**  
  Authors: Yijun Liu, Zeyue Xue, Yanwen Ma, Xiaoxiao Ma, Junhao Zhuang, Jiaqi Shi, Yuming Li, Zijian Lin, Shijia Ge, Xuying Zhang, Haoran Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01798v2.pdf)  
  Keywords: audio-video generation, evaluation, human evaluation, identity, video generation  
- **[EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation](https://arxiv.org/abs/2612.00098v1)**  
  Authors: Yifei Jia, Pengjun Fang, Yazhou Xing, Jingyi Fa, Junhong Ruan, Runtao Liu, Yingqing He, Yaguang Wu, Xiangjun Huang, Qifeng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00098v1.pdf)  
  Keywords: identity, interactive, long video, video generation  
- **[GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References](https://arxiv.org/abs/2611.41197v1)**  
  Authors: Xuan Wang, Song Wang, Bing Deng, Yiru Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41197v1.pdf)  
  Keywords: benchmark, evaluation, identity, video generation  
- **[VidSum-R1: Optimizing Video-to-Video Summarization with GRPO](https://arxiv.org/abs/2611.41138v1)**  
  Authors: Andreas Goulas, Evlampios Apostolidis, Vasileios Mezaris, Ioannis Patras  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.41138v1.pdf)  
  Keywords: evaluation, style, video to video, video-to-video  
- **[DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production](https://arxiv.org/abs/2612.00084v1)**  
  Authors: Dong Xie, Jiaosai Li, Zhilan Yang, Jingkang Wang, Yuyao Kong, Haochen Zhao, Chen Zhu, Jian Peng, Liwei Qian, Xin Pei  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.00084v1.pdf)  
  Keywords: architecture, creative, identity, layout, style, video generation  
- **[Video models are in-context learners](https://arxiv.org/abs/2611.40122v1)**  
  Authors: Andreas Hochlehnert, Thaddäus Wiedemer, Paul Hayes, Thomas Kipf, Been Kim, Robert Geirhos  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.40122v1.pdf)  
  Keywords: few-shot  

### Physical Understanding

*Showing the latest 50 out of 277 papers*

- **[DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator](https://arxiv.org/abs/2612.06298v1)**  
  Authors: Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06298v1.pdf)  
  Keywords: diffusion model, distillation, dynamics, interactive, video diffusion, video generation  
- **[The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](https://arxiv.org/abs/2612.05956v1)**  
  Authors: Tuan Van Vo, Anamika J H, Ian Reid  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05956v1.pdf)  
  Keywords: action-conditioned, novel view, physics, video world model, world model  
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion distillation, distillation, dynamics, streaming, text to video, text-to-video, trajectory, video diffusion  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: benchmark, dynamics, human motion, i2v, image to video, image-to-video, physical, physical simulation, physics, simulation, video generation  
- **[AwakenWM: Scaling Video World Models by Eliciting Broad Visual Dynamics](https://arxiv.org/abs/2612.05175v1)**  
  Authors: Shuyu Wang, Bin Chen, Jiahao Zhan, Xuanyu Zhang, Shijie Zhao, Jian Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05175v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wwwsy03.github.io/AwakenWM)  
  Keywords: dynamics, interactive, video world model, world model  
- **[Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086v1)**  
  Authors: Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon, Hyunwook Choi, Junho Kim, Jong Chul Ye, Sujung Kim, Jin-Hwa Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05086v1.pdf)  
  Keywords: camera control, camera motion, dynamics, simulation, video editing, world model, world simulator  
- **[The Inactivity Shortcut: Improving Physics Rewards and Metrics in Inference-Time Scaling for Video Generation](https://arxiv.org/abs/2612.04640v1)**  
  Authors: Hebao Zhu, Xun Lyu, Pu Ren, Dongxia Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04640v1.pdf)  
  Keywords: evaluation, physical, physical plausibility, physics, text to video, text-to-video, video generation  
- **[Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354v1)**  
  Authors: Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04354v1.pdf)  
  Keywords: diffusion model, dynamics, evaluation, human evaluation, image to video, image-to-video, video diffusion, video generation  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: acceleration, action-conditioned, benchmark, denoising, dynamics, physical, point trajectory, trajectory, video diffusion  
- **[Synchro: Learning a Unified Video World Model with View-Time Autoregression](https://arxiv.org/abs/2612.04228v1)**  
  Authors: Zun Wang, Yicong Hong, Chongjian Ge, Jialu Li, Sihui Ji, Yidong Huang, Hao Tan, Yang Zhou, Mohit Bansal  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04228v1.pdf)  
  Keywords: camera control, distillation, dynamics, efficient, video world model, world model  

### Surveys & Benchmarks

*Showing the latest 50 out of 312 papers*

- **[More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions](https://arxiv.org/abs/2612.05906v1)**  
  Authors: Prajwal Gatti, Simon Jenni, Fabian Caba Heilbron, Dima Damen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05906v1.pdf)  
  Keywords: benchmark, denoising, motion transfer, video generation  
- **[Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation](https://arxiv.org/abs/2612.05610v1)**  
  Authors: Roy Velich, Gal Yona, Noam Rotstein, Daniel Cremers, Thomas Dagès, Hila Chefer, Ron Kimmel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05610v1.pdf)  
  Keywords: benchmark, identity, video generation  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: benchmark, dynamics, human motion, i2v, image to video, image-to-video, physical, physical simulation, physics, simulation, video generation  
- **[Localizing Temporal Errors in AI-Generated Videos via JEPA Predictive Inconsistency](https://arxiv.org/abs/2612.05238v1)**  
  Authors: Zhaoyuan Zhang, Minshan Xie, Tien-Tsin Wong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05238v1.pdf)  
  Keywords: evaluation, video generation  
- **[The Inactivity Shortcut: Improving Physics Rewards and Metrics in Inference-Time Scaling for Video Generation](https://arxiv.org/abs/2612.04640v1)**  
  Authors: Hebao Zhu, Xun Lyu, Pu Ren, Dongxia Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04640v1.pdf)  
  Keywords: evaluation, physical, physical plausibility, physics, text to video, text-to-video, video generation  
- **[Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354v1)**  
  Authors: Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04354v1.pdf)  
  Keywords: diffusion model, dynamics, evaluation, human evaluation, image to video, image-to-video, video diffusion, video generation  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: acceleration, action-conditioned, benchmark, denoising, dynamics, physical, point trajectory, trajectory, video diffusion  
- **[Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)**  
  Authors: Yujiao Shen, Yitian Hu, Linfan Dai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04244v1.pdf)  
  Keywords: benchmark, identity, video generation  
- **[Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174v1)**  
  Authors: Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Gordon Wetzstein, Iro Armeni, Shalini De Mello, Alex Trevithick  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04174v1.pdf)  
  Keywords: benchmark, long video, video generation  
- **[AutoCache: Agent-Designed Caching for Image and Video Generation](https://arxiv.org/abs/2612.03856v1)**  
  Authors: Canyu Shen, Yang Chen, Gezhi Zhu, Xuemei Zhou, Teng Long, Vincent Tao Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03856v1.pdf)  
  Keywords: evaluation, t2v, video generation  

### Text-to-Video Generation

*Showing the latest 50 out of 116 papers*

- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524v1)**  
  Authors: Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05524v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion distillation, distillation, dynamics, streaming, text to video, text-to-video, trajectory, video diffusion  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: acceleration, denoising, sparse attention, t2v, trajectory, video diffusion  
- **[What to Cache for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.04959v1)**  
  Authors: Yishan Huang, Xiaoxi Liang, Haonan An, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04959v1.pdf)  
  Keywords: autoregressive, autoregressive video, image to video, image-to-video, text to video, text-to-video, video generation  
- **[The Inactivity Shortcut: Improving Physics Rewards and Metrics in Inference-Time Scaling for Video Generation](https://arxiv.org/abs/2612.04640v1)**  
  Authors: Hebao Zhu, Xun Lyu, Pu Ren, Dongxia Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04640v1.pdf)  
  Keywords: evaluation, physical, physical plausibility, physics, text to video, text-to-video, video generation  
- **[Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)**  
  Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04334v1.pdf)  
  Keywords: autoregressive, autoregressive video, diffusion model, distillation, image to video, image-to-video, text to video, text-to-video, video diffusion, video generation  
- **[DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](https://arxiv.org/abs/2612.03900v1)**  
  Authors: Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03900v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zhenglin-cheng.com/diffusion_pond)  
  Keywords: autoregressive, autoregressive video, distillation, joint audio-video, text to video, text-to-video  
- **[AutoCache: Agent-Designed Caching for Image and Video Generation](https://arxiv.org/abs/2612.03856v1)**  
  Authors: Canyu Shen, Yang Chen, Gezhi Zhu, Xuemei Zhou, Teng Long, Vincent Tao Hu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03856v1.pdf)  
  Keywords: evaluation, t2v, video generation  
- **[DiRev: Learning Diagnosis for Iterative Prompt Refinement in Video Generation](https://arxiv.org/abs/2612.03782v1)**  
  Authors: Hefei Mei, Longrong Yang, Shanshan Zhao, Lunhao Duan, Qing-Guo Chen, Zhao Xu, Weihua Luo, Shengjie Jin, Minjing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03782v1.pdf)  
  Keywords: t2v, video generation  
- **[The Montage Risk: Probing Emergent Semantic Harms in Text-to-Video Generation](https://arxiv.org/abs/2612.03512v1)**  
  Authors: Wenzhe Xu, Yunqi Xue, Zefeng Chen, Zhijiang Li, Jindong Gu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03512v1.pdf)  
  Keywords: t2v, text to video, text-to-video, video generation  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: benchmark, diffusion transformer, dit, evaluation, film, multi-modal, text to video, text-to-video, video diffusion, video diffusion transformer, video editing  

### Video Editing

*Showing the latest 50 out of 83 papers*

- **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310v1)**  
  Authors: Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06310v1.pdf)  
  Keywords: acceleration, denoising, efficient, video editing, video generation  
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://arxiv.org/abs/2612.05429v1)**  
  Authors: Jintao Zhang, Kai Jiang, Jintao Chen, Deyuan Liu, Yaole Wang, Xu Wang, Jungang Li, Zinan Guo, Qi Jia, Kunyan Dai, Xiaohang Wang, Yangshuai Liu, Haopeng Jin, Jingjiang Zhou, Zikun Dai, Zhanqiang Zhang, Huimei Wu, Shuyue Xiong, Baijun Song, Xuanyi Liu, Siyu Tao, Haoxu Wang, Ran Li, Dechuang Chen, Yuji Wang, Mang Ning, Chengyang Ye, Lei Zhao, Min Zhao, Hongzhou Zhu, Hengkai Tan, Zeyuan Wang, Chendong Xiang, Kaiwen Zheng, Zhijie Deng, Fan Bao, Jianfei Chen, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05429v1.pdf) | [![GitHub](https://img.shields.io/github/stars/shengshu-ai/Vidu-S3?style=social)](https://github.com/shengshu-ai/Vidu-S3) | [![Project](https://img.shields.io/badge/-Project-blue)](https://huggingface.co/GensPI/Vidu-S3)) | [![HuggingFace](https://img.shields.io/badge/-HuggingFace-yellow)](https://huggingface.co/GensPI/Vidu-S3)  
  Keywords: avatar, game, streaming, style, video editing  
- **[Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086v1)**  
  Authors: Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon, Hyunwook Choi, Junho Kim, Jong Chul Ye, Sujung Kim, Jin-Hwa Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05086v1.pdf)  
  Keywords: camera control, camera motion, dynamics, simulation, video editing, world model, world simulator  
- **[MoBack: End-to-End Video Background Replacement with Versatile Guidance](https://arxiv.org/abs/2612.03507v1)**  
  Authors: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai, Yunlong Feng, Zili Yi, Jing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03507v1.pdf)  
  Keywords: benchmark, diffusion transformer, dit, evaluation, film, multi-modal, text to video, text-to-video, video diffusion, video diffusion transformer, video editing  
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

### Video Inpainting & Completion

- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: dynamics, simulation, temporal consistency, video generation, video prediction, world model  
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077v1)**  
  Authors: Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02077v1.pdf)  
  Keywords: dynamics, efficient, video generation, video prediction  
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

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 179 papers*

- **[Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310v1)**  
  Authors: Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06310v1.pdf)  
  Keywords: acceleration, denoising, efficient, video editing, video generation  
- **[More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions](https://arxiv.org/abs/2612.05906v1)**  
  Authors: Prajwal Gatti, Simon Jenni, Fabian Caba Heilbron, Dima Damen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05906v1.pdf)  
  Keywords: benchmark, denoising, motion transfer, video generation  
- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**  
  Authors: Houze Zhu, Yuan Zhang, Tao Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05037v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://atsusawa.github.io/CoLE)  
  Keywords: acceleration, denoising, sparse attention, t2v, trajectory, video diffusion  
- **[Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759v1)**  
  Authors: Guoxi Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04759v1.pdf)  
  Keywords: denoising, game, interactive, layout, streaming, video diffusion  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: acceleration, action-conditioned, benchmark, denoising, dynamics, physical, point trajectory, trajectory, video diffusion  
- **[SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)**  
  Authors: Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04263v1.pdf)  
  Keywords: acceleration, audio-visual generation, camera trajectory, denoising, diffusion model, dit, sound, sparse attention, streaming, trajectory, video generation  
- **[Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation](https://arxiv.org/abs/2612.03240v1)**  
  Authors: Jaa-Yeon Lee, Jong Chul Ye  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03240v1.pdf)  
  Keywords: autoregressive, autoregressive video, denoising, minute-long, temporal consistency, video diffusion, video generation  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: audio-driven, audio-driven avatar, avatar, benchmark, body motion, denoising, keyframe, talking avatar, video generation  
- **[CliffStop: How many steps do WAMs need?](https://arxiv.org/abs/2612.02072v1)**  
  Authors: Hepeng Fan, Xifeng Xue, Yue Ma, Guolei Sun, Haotong Qin, Konrad Schindler, Zixiang Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.02072v1.pdf)  
  Keywords: denoising, distillation, video generation  
- **[Control Trajectory Learning for World Action Models via Hierarchical Action-Structured Predictive Alignment](https://arxiv.org/abs/2612.01879v1)**  
  Authors: Yuxuan Yan, Na Lu, Zexing Wu, Zhuohao Li, Ruofan Yan, Zhilin Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.01879v1.pdf)  
  Keywords: denoising, dynamics, layout, trajectory, video generation  

### World Models & Simulation

*Showing the latest 50 out of 257 papers*

- **[Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)**  
  Authors: Jerry Xiong, Ying Shen, Ismini Lourentzou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06312v1.pdf)  
  Keywords: architecture, autoregressive, autoregressive video, diffusion model, efficient, video diffusion, world model  
- **[DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator](https://arxiv.org/abs/2612.06298v1)**  
  Authors: Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06298v1.pdf)  
  Keywords: diffusion model, distillation, dynamics, interactive, video diffusion, video generation  
- **[The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](https://arxiv.org/abs/2612.05956v1)**  
  Authors: Tuan Van Vo, Anamika J H, Ian Reid  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05956v1.pdf)  
  Keywords: action-conditioned, novel view, physics, video world model, world model  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: benchmark, dynamics, human motion, i2v, image to video, image-to-video, physical, physical simulation, physics, simulation, video generation  
- **[AwakenWM: Scaling Video World Models by Eliciting Broad Visual Dynamics](https://arxiv.org/abs/2612.05175v1)**  
  Authors: Shuyu Wang, Bin Chen, Jiahao Zhan, Xuanyu Zhang, Shijie Zhao, Jian Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05175v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://wwwsy03.github.io/AwakenWM)  
  Keywords: dynamics, interactive, video world model, world model  
- **[Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086v1)**  
  Authors: Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon, Hyunwook Choi, Junho Kim, Jong Chul Ye, Sujung Kim, Jin-Hwa Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05086v1.pdf)  
  Keywords: camera control, camera motion, dynamics, simulation, video editing, world model, world simulator  
- **[Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759v1)**  
  Authors: Guoxi Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04759v1.pdf)  
  Keywords: denoising, game, interactive, layout, streaming, video diffusion  
- **[AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)**  
  Authors: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04328v1.pdf)  
  Keywords: acceleration, action-conditioned, benchmark, denoising, dynamics, physical, point trajectory, trajectory, video diffusion  
- **[Synchro: Learning a Unified Video World Model with View-Time Autoregression](https://arxiv.org/abs/2612.04228v1)**  
  Authors: Zun Wang, Yicong Hong, Chongjian Ge, Jialu Li, Sihui Ji, Yidong Huang, Hao Tan, Yang Zhou, Mohit Bansal  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04228v1.pdf)  
  Keywords: camera control, distillation, dynamics, efficient, video world model, world model  
- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049v1)**  
  Authors: Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.04049v1.pdf)  
  Keywords: dynamics, simulation, temporal consistency, video generation, video prediction, world model  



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
