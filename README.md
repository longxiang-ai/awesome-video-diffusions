# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-video-diffusions/)**: an interactive paper map, monthly trends, topic network, co-author network and author rankings of every tracked paper.

> Last Update: 2026-12-14 12:43:09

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

- [3D-aware Video Generation](#3d-aware-video-generation) (59 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (192 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (373 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (41 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (318 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (45 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (78 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (232 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (130 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (269 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (304 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (105 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (82 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (20 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (174 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (263 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

*Showing the latest 50 out of 59 papers*

- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: distillation, dynamics, game, multi-view video, physical, video generation, world model  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v1.pdf)  
  Keywords: benchmark, controllable, driving, driving world model, evaluation, interactive, multi-view video, simulation, video generation, world model  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: benchmark, dit, efficient, evaluation, novel view, video diffusion, video dit  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: camera-conditioned, distillation, i2v, novel view, t2v, video diffusion  
- **[ForceEdit: Scaling Multi-Turn Image Editing to 1,000 Turns](https://arxiv.org/abs/2612.16323v2)**  
  Authors: Chia-Ming Lee, Ming-Ching Chang, Xin Li, Yu-Lun Liu, Chih-Chung Hsu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16323v2.pdf)  
  Keywords: 3d video, acceleration, rectified flow, video editing  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: camera motion, controllable, diffusion model, novel view, sound, video diffusion, video world model, world model  
- **[Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos](https://arxiv.org/abs/2612.14568v1)**  
  Authors: Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14568v1.pdf)  
  Keywords: efficient, novel view, video generation  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: avatar, film, identity, style, video editing, view-consistent  
- **[Truth from Dreams: Reconciling Generated and Real Views for Monocular Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.12859v1)**  
  Authors: Zijia Dai, Yongqi Mao, Zhishuo Liu, Wei Xu, Qifeng Chen, Laurent Kneip, Guotao Meng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12859v1.pdf)  
  Keywords: novel view, video generation  
- **[UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656v1)**  
  Authors: Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11656v1.pdf)  
  Keywords: action-conditioned, architecture, dynamics, efficient, embodied, multi-view video, multi-view video generation, physical, video generation  

### Applications

*Showing the latest 50 out of 192 papers*

- **[DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation](https://arxiv.org/abs/2612.18615v1)**  
  Authors: Xiaoxi Liang, Yishan Huang, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18615v1.pdf)  
  Keywords: autoregressive, autoregressive video, distillation, game, interactive, streaming, video generation  
- **[TeachSim: Simulating Teachable Moments for Teacher Education with Decision-Centered Video Generation](https://arxiv.org/abs/2612.17713v1)**  
  Authors: Jinhui Ouyang, Yun Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17713v1.pdf)  
  Keywords: education, film, video generation  
- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: distillation, dynamics, game, multi-view video, physical, video generation, world model  
- **[Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v1)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v1.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: architecture, autonomous driving, driving, driving world model, trajectory, video generation, world model  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v1.pdf)  
  Keywords: benchmark, controllable, driving, driving world model, evaluation, interactive, multi-view video, simulation, video generation, world model  
- **[Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924v1)**  
  Authors: Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16924v1.pdf)  
  Keywords: film, image to video, image-to-video, trajectory  
- **[Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance](https://arxiv.org/abs/2612.16660v1)**  
  Authors: Jaehyun Lee, Nojun Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16660v1.pdf)  
  Keywords: embodied, i2v, image to video, image-to-video, temporal consistency, video generation  
- **[Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance](https://arxiv.org/abs/2612.16177v1)**  
  Authors: Edoardo Fazzari, Nicola Messina, Alberto Vignola, Luca Morgantini, Fabrizio Falchi, Simone Crivellaro, Cesare Stefanini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16177v1.pdf)  
  Keywords: education, efficient, medical, video to video, video-to-video  
- **[Genius-Holo: Unified Robot Learning with Semantic World Prediction](https://arxiv.org/abs/2612.15208v2)**  
  Authors: Jianyu Wang, Qian Ye, Xinlin Wang, Siran Xianyu, Zhen Wang, Lu Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15208v2.pdf)  
  Keywords: dynamics, physical, robot learning, simulation, video generation  
- **[Who Says What? Controlling Speaker Assignment in Joint Audio-Video Generation](https://arxiv.org/abs/2612.14429v1)**  
  Authors: Yu Wang, Juhyung Ha, Frangil M Ramirez, Chaoqi Zhang, Manikya Venkata Gnaneswar Villuri, David J. Crandall  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14429v1.pdf)  
  Keywords: audio-video generation, benchmark, driving, joint audio-video, video generation  

### Architecture & Efficiency

*Showing the latest 50 out of 373 papers*

- **[DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation](https://arxiv.org/abs/2612.18615v1)**  
  Authors: Xiaoxi Liang, Yishan Huang, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18615v1.pdf)  
  Keywords: autoregressive, autoregressive video, distillation, game, interactive, streaming, video generation  
- **[SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1)**  
  Authors: Md Haider Zama, David Romero, Salman Khan, Ivan Laptev, Fabio Pizzati  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17344v1.pdf)  
  Keywords: diffusion model, distillation, keyframe, physical, physical plausibility, video diffusion, video generation  
- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: distillation, dynamics, game, multi-view video, physical, video generation, world model  
- **[Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v1)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v1.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: architecture, autonomous driving, driving, driving world model, trajectory, video generation, world model  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: benchmark, dit, efficient, evaluation, novel view, video diffusion, video dit  
- **[Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera](https://arxiv.org/abs/2612.16863v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Yi-Zhe Song, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16863v1.pdf)  
  Keywords: camera control, camera trajectory, diffusion transformer, dit, image to video, image-to-video, trajectory, video diffusion, video diffusion transformer, video generation  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: camera-conditioned, distillation, i2v, novel view, t2v, video diffusion  
- **[Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion](https://arxiv.org/abs/2612.16349v1)**  
  Authors: Jusen Du, Yuyang Zhao, Yu Cheng, Song Han, Han Cai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16349v1.pdf) | [![GitHub](https://img.shields.io/github/stars/JusenD/FrameAttention?style=social)](https://github.com/JusenD/FrameAttention)  
  Keywords: efficient, sparse attention, video diffusion  
- **[ForceEdit: Scaling Multi-Turn Image Editing to 1,000 Turns](https://arxiv.org/abs/2612.16323v2)**  
  Authors: Chia-Ming Lee, Ming-Ching Chang, Xin Li, Yu-Lun Liu, Chih-Chung Hsu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16323v2.pdf)  
  Keywords: 3d video, acceleration, rectified flow, video editing  
- **[Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance](https://arxiv.org/abs/2612.16177v1)**  
  Authors: Edoardo Fazzari, Nicola Messina, Alberto Vignola, Luca Morgantini, Fabrizio Falchi, Simone Crivellaro, Cesare Stefanini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16177v1.pdf)  
  Keywords: education, efficient, medical, video to video, video-to-video  

### Audio & Multi-modal

- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v1)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v1.pdf)  
  Keywords: audio-driven, autoregressive, avatar, interactive, talking head, video diffusion  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: camera motion, controllable, diffusion model, novel view, sound, video diffusion, video world model, world model  
- **[Who Says What? Controlling Speaker Assignment in Joint Audio-Video Generation](https://arxiv.org/abs/2612.14429v1)**  
  Authors: Yu Wang, Juhyung Ha, Frangil M Ramirez, Chaoqi Zhang, Manikya Venkata Gnaneswar Villuri, David J. Crandall  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14429v1.pdf)  
  Keywords: audio-video generation, benchmark, driving, joint audio-video, video generation  
- **[StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation](https://arxiv.org/abs/2612.12344v1)**  
  Authors: Qirui Chen, Lunjie Zhu, Yumeng Zhang, Jun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12344v1.pdf)  
  Keywords: acceleration, audio-video generation, denoising, joint audio-video, sparse attention, video diffusion, video generation  
- **[Plan2Stream: Real-Time Long Audio-Video Generation with Continuous Planning](https://arxiv.org/abs/2612.12018v1)**  
  Authors: Lin Zhao, Xinru Jiang, Zhengang Li, Hyeonho Jeong, Hongwu Peng, Haoran You, Ohiremen Dibua, Yan Kang, Xue Lin, Yifan Gong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12018v1.pdf)  
  Keywords: audio-video generation, denoising, layout, streaming, video generation  
- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)**  
  Authors: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11702v1.pdf)  
  Keywords: benchmark, interactive, multi-modal, video diffusion  
- **[AVCache: Cross-Modal-Aware Diffusion Caching for Fast Audio-Video Generation](https://arxiv.org/abs/2612.11383v1)**  
  Authors: Jiahao Tian, Qingsong Xie, Zhifeng Li, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11383v1.pdf)  
  Keywords: acceleration, audio-video generation, dit, video diffusion, video generation, video-to-audio  
- **[UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views](https://arxiv.org/abs/2612.10796v1)**  
  Authors: Tingjun Li, He Guan, Yuxi Wang, Guoqiang Zhong, Zhaoxiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10796v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://tingtingpius.github.io/Uniscene)  
  Keywords: diffusion transformer, multi-modal, novel view, video diffusion, video diffusion transformer  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: identity, speech-driven, talking head, video generation  
- **[AVANT: Agentic Audio-Video Editing with Attention Control](https://arxiv.org/abs/2612.08199v1)**  
  Authors: Wen Zhang, Jiacong Xu, Dingqiang Ye, Vishal M. Patel  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08199v1.pdf)  
  Keywords: audio-video generation, benchmark, controllable, denoising, evaluation, instruction-guided, joint audio-video, video editing, video generation  

### Controllable Generation

*Showing the latest 50 out of 318 papers*

- **[Action-Conditioned Video World Model as a Generalist Robotic Data Platform](https://arxiv.org/abs/2612.18985v1)**  
  Authors: Weiyang Jin, Haoyu Wu, Songchun Zhang, Jun-hao Zhuang, Yaowei Li, Zihan Su, Yuming Li, Haoran Li, Xinyu Lian, Xiaoxiao Ma, Sihan Xu, Shuai Liu, Haoyang Huang, Zeyue Xue, Nan Duan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18985v1.pdf)  
  Keywords: action-conditioned, evaluation, trajectory, video world model, world model  
- **[SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1)**  
  Authors: Md Haider Zama, David Romero, Salman Khan, Ivan Laptev, Fabio Pizzati  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17344v1.pdf)  
  Keywords: diffusion model, distillation, keyframe, physical, physical plausibility, video diffusion, video generation  
- **[Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v1)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v1.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: architecture, autonomous driving, driving, driving world model, trajectory, video generation, world model  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v1.pdf)  
  Keywords: benchmark, controllable, driving, driving world model, evaluation, interactive, multi-view video, simulation, video generation, world model  
- **[Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924v1)**  
  Authors: Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16924v1.pdf)  
  Keywords: film, image to video, image-to-video, trajectory  
- **[Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera](https://arxiv.org/abs/2612.16863v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Yi-Zhe Song, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16863v1.pdf)  
  Keywords: camera control, camera trajectory, diffusion transformer, dit, image to video, image-to-video, trajectory, video diffusion, video diffusion transformer, video generation  
- **[Planopolis: From a Single Layout to a Realistic 3D Urban World](https://arxiv.org/abs/2612.16851v1)**  
  Authors: Sangoh Kim, Jinhyeok Choi, Soojong Jeon, Youngjin Shin, Yoonchan Kim, Namwoo Kim, Donghyun Yoon, Yoonjin Yoon, Seungryong Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16851v1.pdf)  
  Keywords: layout, video diffusion  
- **[ShotFix: Agentic Tree Search for Multi-Shot Video Generation](https://arxiv.org/abs/2612.16083v1)**  
  Authors: Hyomin Kim, Seohwan Yun, Ye Rin Kim, Donghwan Chi, Yongjin Kim, Doyup Lee, Sungwoong Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16083v1.pdf)  
  Keywords: keyframe, video generation  
- **[Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909v1)**  
  Authors: Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15909v1.pdf)  
  Keywords: camera motion, controllable, diffusion model, novel view, sound, video diffusion, video world model, world model  
- **[EgoStage: Scene-Grounded Egocentric Video and 3D Hand Motion Generation](https://arxiv.org/abs/2612.15791v1)**  
  Authors: Bikram Boote, Ozgur Kara, Junho Kim, James M Rehg  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15791v1.pdf)  
  Keywords: camera motion, trajectory, video diffusion, video generation  

### Human & Character Animation

- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v1)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v1.pdf)  
  Keywords: audio-driven, autoregressive, avatar, interactive, talking head, video diffusion  
- **[WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://arxiv.org/abs/2612.13700v1)**  
  Authors: Mengting Chen, Zuan Gao, Taihang Hu, Yefeng Shen, Xingjian Wang, Zhao Wang, Zhengtao Wu, Hao Yan, Ge Wu, Hao Sun, Tao Liu, Yaqi Cai, Wei Li, Bo Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13700v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://taobaotmall-algorithmproducts.github.io/wearact)  
  Keywords: benchmark, efficient, interactive, streaming, video editing, virtual try-on  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: avatar, film, identity, style, video editing, view-consistent  
- **[MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling](https://arxiv.org/abs/2612.13011v1)**  
  Authors: Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan, Lin Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13011v1.pdf)  
  Keywords: body motion, camera motion, camera trajectory, dynamics, trajectory, video generation, world model  
- **[D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696v1)**  
  Authors: Haijie Yang, indi Bao, Hongliang Zhang, Yu Zheng, Dongfang Wang, Jian Bi, Fuji Yang, Yixuan Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08696v1.pdf)  
  Keywords: identity, speech-driven, talking head, video generation  
- **[OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry](https://arxiv.org/abs/2612.06925v1)**  
  Authors: Jiayi Wu, Zhimin Chen, Rui Zhao, Florian Schiffers, Xinjie Li, Zhenyu Liao, Yezhou Yang, Vimal Bhat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.06925v1.pdf)  
  Keywords: camera control, denoising, diffusion model, human motion, identity, video diffusion, video generation, video synthesis  
- **[More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions](https://arxiv.org/abs/2612.05906v1)**  
  Authors: Prajwal Gatti, Simon Jenni, Fabian Caba Heilbron, Dima Damen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05906v1.pdf)  
  Keywords: benchmark, denoising, motion transfer, video generation  
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://arxiv.org/abs/2612.05429v3)**  
  Authors: Jintao Zhang, Kai Jiang, Jintao Chen, Deyuan Liu, Yaole Wang, Xu Wang, Jungang Li, Zinan Guo, Qi Jia, Kunyan Dai, Xiaohang Wang, Yangshuai Liu, Haopeng Jin, Jingjiang Zhou, Zikun Dai, Zhanqiang Zhang, Huimei Wu, Shuyue Xiong, Baijun Song, Xuanyi Liu, Siyu Tao, Haoxu Wang, Ran Li, Dechuang Chen, Yuji Wang, Mang Ning, Chengyang Ye, Lei Zhao, Min Zhao, Hongzhou Zhu, Hengkai Tan, Zeyuan Wang, Chendong Xiang, Kaiwen Zheng, Zhijie Deng, Fan Bao, Jianfei Chen, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05429v3.pdf) | [![GitHub](https://img.shields.io/github/stars/shengshu-ai/Vidu-S3?style=social)](https://github.com/shengshu-ai/Vidu-S3) | [![Project](https://img.shields.io/badge/-Project-blue)](https://huggingface.co/GensPI/Vidu-S3)) | [![HuggingFace](https://img.shields.io/badge/-HuggingFace-yellow)](https://huggingface.co/GensPI/Vidu-S3)  
  Keywords: avatar, game, streaming, style, video editing  
- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**  
  Authors: León Begiristain, Adam Kortylewski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.05419v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genintel.github.io/InterPlay)  
  Keywords: benchmark, dynamics, human motion, i2v, image to video, image-to-video, physical, physical simulation, physics, simulation, video generation  
- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219v1)**  
  Authors: Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.03219v1.pdf)  
  Keywords: audio-driven, audio-driven avatar, avatar, benchmark, body motion, denoising, keyframe, talking avatar, video generation  

### Image-to-Video Generation

*Showing the latest 50 out of 78 papers*

- **[Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924v1)**  
  Authors: Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16924v1.pdf)  
  Keywords: film, image to video, image-to-video, trajectory  
- **[Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera](https://arxiv.org/abs/2612.16863v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Yi-Zhe Song, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16863v1.pdf)  
  Keywords: camera control, camera trajectory, diffusion transformer, dit, image to video, image-to-video, trajectory, video diffusion, video diffusion transformer, video generation  
- **[Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance](https://arxiv.org/abs/2612.16660v1)**  
  Authors: Jaehyun Lee, Nojun Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16660v1.pdf)  
  Keywords: embodied, i2v, image to video, image-to-video, temporal consistency, video generation  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: camera-conditioned, distillation, i2v, novel view, t2v, video diffusion  
- **[Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777v1)**  
  Authors: Liujia Ma, Yiming Hao, Jiewen Xiao, Yuantao Chen, Mutian Xu, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14777v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genuxtech.com/research/object-anchor)  
  Keywords: evaluation, i2v, identity, motion control, video generation  
- **[FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation](https://arxiv.org/abs/2612.13637v1)**  
  Authors: Donggang Li, Yifan Zhou, Peiyuan Zhang, Mingxin Liu, Xuanyi Zhou, Qibing Ren, Xue Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13637v1.pdf)  
  Keywords: benchmark, evaluation, image to video, image-to-video, physical, physical plausibility, temporal consistency, video generation  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: denoising, image to video, image-to-video, layout, sparse attention, streaming, text to video, text-to-video, video editing, video generation, video to video, video-to-video  
- **[Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation](https://arxiv.org/abs/2612.10531v2)**  
  Authors: Ruoliu Yang, Baiang Li, Xin Lin, Wei Xiong, Felix Heide  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10531v2.pdf)  
  Keywords: camera motion, i2v, image to video, image-to-video, physical, physics, trajectory, video generation  
- **[TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets](https://arxiv.org/abs/2612.09221v1)**  
  Authors: Hossein Entezari Zarch, Lingyi Liu, Binh Tang, Baolin Li, Shaojing Li, Murali Annavaram  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09221v1.pdf)  
  Keywords: image to video, image-to-video, long video, sparse attention, text to video, text-to-video, video diffusion, video generation  
- **[Different Students, Different Physics: Teacher-Student Comparisons on Physics-IQ Verified](https://arxiv.org/abs/2612.09119v1)**  
  Authors: Raghav Kachroo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09119v1.pdf)  
  Keywords: benchmark, distillation, evaluation, i2v, image to video, image-to-video, layout, leaderboard, physical, physics  

### Long Video Generation

*Showing the latest 50 out of 232 papers*

- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v1)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v1.pdf)  
  Keywords: audio-driven, autoregressive, avatar, interactive, talking head, video diffusion  
- **[DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation](https://arxiv.org/abs/2612.18615v1)**  
  Authors: Xiaoxi Liang, Yishan Huang, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18615v1.pdf)  
  Keywords: autoregressive, autoregressive video, distillation, game, interactive, streaming, video generation  
- **[Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance](https://arxiv.org/abs/2612.16660v1)**  
  Authors: Jaehyun Lee, Nojun Kwak  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16660v1.pdf)  
  Keywords: embodied, i2v, image to video, image-to-video, temporal consistency, video generation  
- **[SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation](https://arxiv.org/abs/2612.15740v1)**  
  Authors: Bowen Lin, Zhenghui Guo, Fanjiang Ye, Boyuan Zhang, Sheng Di, Chengming Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15740v1.pdf) | [![GitHub](https://img.shields.io/github/stars/linbowen0719-beep/SuBitKV?style=social)](https://github.com/linbowen0719-beep/SuBitKV)  
  Keywords: autoregressive, autoregressive video, video generation, world model  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: autoregressive, autoregressive video, denoising, dynamics, identity, layout, long video, minute-long, video diffusion, video generation  
- **[Reference Forcing: Multi-Round Interactive Streaming Video Generation with Visual References](https://arxiv.org/abs/2612.15059v1)**  
  Authors: Minghao Yang, Zechen Bai, Hao Jiang, Guorui Song, Kangjie Chen, Dake Zhong, Luyuan Zhang, Feice Huang, Zihan Gao, Guoxin Zhang, Alex Jinpeng Wang, Haoqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15059v1.pdf)  
  Keywords: benchmark, identity, interactive, reference-guided, streaming, streaming video generation, video generation  
- **[From Local Scores to Local Laws: Limits and Guarantees of Temporal Locality in Video Diffusion](https://arxiv.org/abs/2612.14941v1)**  
  Authors: Junwei Su, Xingyu Xia, Shan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14941v1.pdf)  
  Keywords: autoregressive, denoising, long video, video diffusion  
- **[DipMem: Hour-Scale Narrative Video Generation via Text-Guided Retrieval of Diversity-Preserving Memory](https://arxiv.org/abs/2612.14514v1)**  
  Authors: Qixin Hu, Youngrae Kim, Hong-En Chen, C. -C. Jay Kuo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14514v1.pdf)  
  Keywords: autoregressive, video diffusion, video generation  
- **[WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://arxiv.org/abs/2612.13700v1)**  
  Authors: Mengting Chen, Zuan Gao, Taihang Hu, Yefeng Shen, Xingjian Wang, Zhao Wang, Zhengtao Wu, Hao Yan, Ge Wu, Hao Sun, Tao Liu, Yaqi Cai, Wei Li, Bo Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13700v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://taobaotmall-algorithmproducts.github.io/wearact)  
  Keywords: benchmark, efficient, interactive, streaming, video editing, virtual try-on  
- **[FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation](https://arxiv.org/abs/2612.13637v1)**  
  Authors: Donggang Li, Yifan Zhou, Peiyuan Zhang, Mingxin Liu, Xuanyi Zhou, Qibing Ren, Xue Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13637v1.pdf)  
  Keywords: benchmark, evaluation, image to video, image-to-video, physical, physical plausibility, temporal consistency, video generation  

### Personalization & Customization

*Showing the latest 50 out of 130 papers*

- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: autoregressive, autoregressive video, denoising, dynamics, identity, layout, long video, minute-long, video diffusion, video generation  
- **[Reference Forcing: Multi-Round Interactive Streaming Video Generation with Visual References](https://arxiv.org/abs/2612.15059v1)**  
  Authors: Minghao Yang, Zechen Bai, Hao Jiang, Guorui Song, Kangjie Chen, Dake Zhong, Luyuan Zhang, Feice Huang, Zihan Gao, Guoxin Zhang, Alex Jinpeng Wang, Haoqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15059v1.pdf)  
  Keywords: benchmark, identity, interactive, reference-guided, streaming, streaming video generation, video generation  
- **[Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777v1)**  
  Authors: Liujia Ma, Yiming Hao, Jiewen Xiao, Yuantao Chen, Mutian Xu, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14777v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genuxtech.com/research/object-anchor)  
  Keywords: evaluation, i2v, identity, motion control, video generation  
- **[DeSMo: Unlocking the Potential of Image Data for Video DiTs via Decoupling Subject-Motion](https://arxiv.org/abs/2612.14313v1)**  
  Authors: Jie Qin, Yiming Hao, Jiayi Zhu, Zhongjin Luo, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14313v1.pdf)  
  Keywords: dynamics, identity, video synthesis  
- **[Out of Nowhere: Geometry-Grounded, Training-Free Insertion of Vulnerable Road Users for Stress-Testing Driving Models](https://arxiv.org/abs/2612.14180v1)**  
  Authors: Nima Sedaghat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14180v1.pdf)  
  Keywords: benchmark, diffusion model, driving, style, trajectory, video diffusion  
- **[ANIMACT: What Breaks When Characters Meet? A Capability Taxonomy for Multi-Reference Animated Video Generation](https://arxiv.org/abs/2612.13992v1)**  
  Authors: Shweta Bhardwaj, Ankit Khedia, Rachana Yalla, Navaneeth Bodla, Tianyi Zhou, Tom Goldstein  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13992v1.pdf)  
  Keywords: benchmark, evaluation, human evaluation, identity, physical, video generation  
- **[Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](https://arxiv.org/abs/2612.13678v1)**  
  Authors: Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13678v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://program2video.github.io)  
  Keywords: controllable, creative, diffusion transformer, identity, interactive, layout, physics, video diffusion, video diffusion transformer, video generation  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: avatar, film, identity, style, video editing, view-consistent  
- **[Evaluating and Optimizing Scene Constraints in Video Generation](https://arxiv.org/abs/2612.13012v1)**  
  Authors: Wenhao Che, Bolun Chu, Haolang Lu, Guoshun Nan, Junning Liu, Yuanlong Yu, Jialin Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13012v1.pdf)  
  Keywords: benchmark, dynamics, evaluation, identity, text to video, text-to-video, video generation  
- **[Unifying Trajectory and Distribution Supervision for Efficient Two-Step Diffusion Generation](https://arxiv.org/abs/2612.12794v1)**  
  Authors: Zhijun Song, Yinbo Liu, Peng Zhang, Yang Zhou, Fei Wang, Daiguo Zhou, Jian Luan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12794v1.pdf)  
  Keywords: distillation, efficient, style, trajectory, video generation  

### Physical Understanding

*Showing the latest 50 out of 269 papers*

- **[SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1)**  
  Authors: Md Haider Zama, David Romero, Salman Khan, Ivan Laptev, Fabio Pizzati  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17344v1.pdf)  
  Keywords: diffusion model, distillation, keyframe, physical, physical plausibility, video diffusion, video generation  
- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: motion editing, physical, text-driven video, video generation, video to video, video-to-video  
- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: distillation, dynamics, game, multi-view video, physical, video generation, world model  
- **[Evaluating and Improving Emotion Alignment in Human-Centric Video Generation via Human Preferences](https://arxiv.org/abs/2612.16259v1)**  
  Authors: Haoyuan Xia, Hui Li, Chunyu Li, Chaoyang Zhang, Hongyan Xiang, Baoyou Chen, Dong Liu, Siyu Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16259v1.pdf) | [![GitHub](https://img.shields.io/github/stars/fudan-generative-vision/EmoPref?style=social)](https://github.com/fudan-generative-vision/EmoPref)  
  Keywords: dynamics, evaluation, video generation  
- **[Genius-Holo: Unified Robot Learning with Semantic World Prediction](https://arxiv.org/abs/2612.15208v2)**  
  Authors: Jianyu Wang, Qian Ye, Xinlin Wang, Siran Xianyu, Zhen Wang, Lu Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15208v2.pdf)  
  Keywords: dynamics, physical, robot learning, simulation, video generation  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: autoregressive, autoregressive video, denoising, dynamics, identity, layout, long video, minute-long, video diffusion, video generation  
- **[AMODE: Action-Grounded Motion Decomposition for Efficient Visual World Models](https://arxiv.org/abs/2612.15008v1)**  
  Authors: Le-Tuan Nguyen, Minh-Duong Nguyen, Dung D. Le  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15008v1.pdf)  
  Keywords: action-conditioned, dynamics, efficient, visual world model, world model  
- **[Latent Motion Alignment for Video Diffusion](https://arxiv.org/abs/2612.14631v1)**  
  Authors: Nick Stracke, Kolja Bauer, Björn Ommer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14631v1.pdf)  
  Keywords: dynamics, flow matching, video diffusion  
- **[DeSMo: Unlocking the Potential of Image Data for Video DiTs via Decoupling Subject-Motion](https://arxiv.org/abs/2612.14313v1)**  
  Authors: Jie Qin, Yiming Hao, Jiayi Zhu, Zhongjin Luo, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14313v1.pdf)  
  Keywords: dynamics, identity, video synthesis  
- **[ANIMACT: What Breaks When Characters Meet? A Capability Taxonomy for Multi-Reference Animated Video Generation](https://arxiv.org/abs/2612.13992v1)**  
  Authors: Shweta Bhardwaj, Ankit Khedia, Rachana Yalla, Navaneeth Bodla, Tianyi Zhou, Tom Goldstein  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13992v1.pdf)  
  Keywords: benchmark, evaluation, human evaluation, identity, physical, video generation  

### Surveys & Benchmarks

*Showing the latest 50 out of 304 papers*

- **[Action-Conditioned Video World Model as a Generalist Robotic Data Platform](https://arxiv.org/abs/2612.18985v1)**  
  Authors: Weiyang Jin, Haoyu Wu, Songchun Zhang, Jun-hao Zhuang, Yaowei Li, Zihan Su, Yuming Li, Haoran Li, Xinyu Lian, Xiaoxiao Ma, Sihan Xu, Shuai Liu, Haoyang Huang, Zeyue Xue, Nan Duan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18985v1.pdf)  
  Keywords: action-conditioned, evaluation, trajectory, video world model, world model  
- **[ArchaeoRestore: 3D Archaeological Restoration via Text-Guided Video Generation](https://arxiv.org/abs/2612.18421v1)**  
  Authors: Yiming Du, Xuqin Wang, Yang Bai, Tao Wu, Zihao Zhu, Jianfei LI, Riccardo Marin, Gitta Kutyniok, David Rügamer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18421v1.pdf)  
  Keywords: evaluation, video generation, video restoration  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v1.pdf)  
  Keywords: benchmark, controllable, driving, driving world model, evaluation, interactive, multi-view video, simulation, video generation, world model  
- **[Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999v1)**  
  Authors: Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16999v1.pdf)  
  Keywords: benchmark, dit, efficient, evaluation, novel view, video diffusion, video dit  
- **[Evaluating and Improving Emotion Alignment in Human-Centric Video Generation via Human Preferences](https://arxiv.org/abs/2612.16259v1)**  
  Authors: Haoyuan Xia, Hui Li, Chunyu Li, Chaoyang Zhang, Hongyan Xiang, Baoyou Chen, Dong Liu, Siyu Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16259v1.pdf) | [![GitHub](https://img.shields.io/github/stars/fudan-generative-vision/EmoPref?style=social)](https://github.com/fudan-generative-vision/EmoPref)  
  Keywords: dynamics, evaluation, video generation  
- **[Reference Forcing: Multi-Round Interactive Streaming Video Generation with Visual References](https://arxiv.org/abs/2612.15059v1)**  
  Authors: Minghao Yang, Zechen Bai, Hao Jiang, Guorui Song, Kangjie Chen, Dake Zhong, Luyuan Zhang, Feice Huang, Zihan Gao, Guoxin Zhang, Alex Jinpeng Wang, Haoqian Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15059v1.pdf)  
  Keywords: benchmark, identity, interactive, reference-guided, streaming, streaming video generation, video generation  
- **[Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777v1)**  
  Authors: Liujia Ma, Yiming Hao, Jiewen Xiao, Yuantao Chen, Mutian Xu, Xiaoguang Han  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14777v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://genuxtech.com/research/object-anchor)  
  Keywords: evaluation, i2v, identity, motion control, video generation  
- **[Who Says What? Controlling Speaker Assignment in Joint Audio-Video Generation](https://arxiv.org/abs/2612.14429v1)**  
  Authors: Yu Wang, Juhyung Ha, Frangil M Ramirez, Chaoqi Zhang, Manikya Venkata Gnaneswar Villuri, David J. Crandall  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14429v1.pdf)  
  Keywords: audio-video generation, benchmark, driving, joint audio-video, video generation  
- **[Out of Nowhere: Geometry-Grounded, Training-Free Insertion of Vulnerable Road Users for Stress-Testing Driving Models](https://arxiv.org/abs/2612.14180v1)**  
  Authors: Nima Sedaghat  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14180v1.pdf)  
  Keywords: benchmark, diffusion model, driving, style, trajectory, video diffusion  
- **[RobotDLSS: Sim-to-Real Rendering from Reference Images](https://arxiv.org/abs/2612.14021v2)**  
  Authors: Xinyu Zhang, Tobias Jülg, Naman Shah, Max Argus, Jason Lee, Winson Han, Sumeet Batra, Rohun Tripathi, Jiafei Duan, Dieter Fox  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14021v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://allenai.github.io/RobotDLSS)  
  Keywords: evaluation, robot learning, robotics, simulation, video generation  

### Text-to-Video Generation

*Showing the latest 50 out of 105 papers*

- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: motion editing, physical, text-driven video, video generation, video to video, video-to-video  
- **[WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406v1)**  
  Authors: Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16406v1.pdf)  
  Keywords: camera-conditioned, distillation, i2v, novel view, t2v, video diffusion  
- **[Rig Attention: Training-Free Multi-Camera Video Generation](https://arxiv.org/abs/2612.14551v1)**  
  Authors: Or Greenberg, Michael Green, Eran Kishon, Dan Levi, Dani Lischinski  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14551v1.pdf)  
  Keywords: text to video, text-to-video, video diffusion, video generation  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: denoising, image to video, image-to-video, layout, sparse attention, streaming, text to video, text-to-video, video editing, video generation, video to video, video-to-video  
- **[Evaluating and Optimizing Scene Constraints in Video Generation](https://arxiv.org/abs/2612.13012v1)**  
  Authors: Wenhao Che, Bolun Chu, Haolang Lu, Guoshun Nan, Junning Liu, Yuanlong Yu, Jialin Zhuang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13012v1.pdf)  
  Keywords: benchmark, dynamics, evaluation, identity, text to video, text-to-video, video generation  
- **[Noise Forcing: Noise-Aware Teacher Supervision for Few-Step Visual Generation](https://arxiv.org/abs/2612.10879v1)**  
  Authors: Yijing Cui, Conglang Zhang, Zihao Yang, Zhanpeng Ouyang, Zhiyu Shen, Kaicheng Zhang, Yanqi Bao, Weiqiang Ren, Qian Zhang, Zhen Dong, Zhengqing Chen, Bin Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10879v1.pdf)  
  Keywords: distillation, efficient, text to video, text-to-video, video generation  
- **[Temporally Rotated Contrast Guidance for Text-to-Video Diffusion Models](https://arxiv.org/abs/2612.10182v1)**  
  Authors: Dongze Wu, Litong Liu, Hongyu Xue, Jing Qi, Xuanzhou Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10182v1.pdf)  
  Keywords: denoising, temporal consistency, text to video, text-to-video, video diffusion  
- **[TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets](https://arxiv.org/abs/2612.09221v1)**  
  Authors: Hossein Entezari Zarch, Lingyi Liu, Binh Tang, Baolin Li, Shaojing Li, Murali Annavaram  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09221v1.pdf)  
  Keywords: image to video, image-to-video, long video, sparse attention, text to video, text-to-video, video diffusion, video generation  
- **[CultureLens: Steerable Human-AI Video Storytelling with Cultural Transcreation Strategies](https://arxiv.org/abs/2612.08975v1)**  
  Authors: Xiangze Meng, Hua Xuan Qin, Rui Yu, Xinyue Wang, Anyi Rao, Pan Hui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.08975v1.pdf)  
  Keywords: creative, interactive, text to video, text-to-video, video generation  
- **[Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837v1)**  
  Authors: Alyx Liao, Vaclav Volhejn, Amelie Royer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.07837v1.pdf)  
  Keywords: autonomous driving, driving, game, interactive, physics, robotics, simulation, text to video, text-to-video, world model  

### Video Editing

*Showing the latest 50 out of 82 papers*

- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Authors: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17336v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://agentic-video-motion-editing.github.io)  
  Keywords: motion editing, physical, text-driven video, video generation, video to video, video-to-video  
- **[ForceEdit: Scaling Multi-Turn Image Editing to 1,000 Turns](https://arxiv.org/abs/2612.16323v2)**  
  Authors: Chia-Ming Lee, Ming-Ching Chang, Xin Li, Yu-Lun Liu, Chih-Chung Hsu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16323v2.pdf)  
  Keywords: 3d video, acceleration, rectified flow, video editing  
- **[Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance](https://arxiv.org/abs/2612.16177v1)**  
  Authors: Edoardo Fazzari, Nicola Messina, Alberto Vignola, Luca Morgantini, Fabrizio Falchi, Simone Crivellaro, Cesare Stefanini  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16177v1.pdf)  
  Keywords: education, efficient, medical, video to video, video-to-video  
- **[WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://arxiv.org/abs/2612.13700v1)**  
  Authors: Mengting Chen, Zuan Gao, Taihang Hu, Yefeng Shen, Xingjian Wang, Zhao Wang, Zhengtao Wu, Hao Yan, Ge Wu, Hao Sun, Tao Liu, Yaqi Cai, Wei Li, Bo Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13700v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://taobaotmall-algorithmproducts.github.io/wearact)  
  Keywords: benchmark, efficient, interactive, streaming, video editing, virtual try-on  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: denoising, image to video, image-to-video, layout, sparse attention, streaming, text to video, text-to-video, video editing, video generation, video to video, video-to-video  
- **[TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://arxiv.org/abs/2612.13194v1)**  
  Authors: Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13194v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://visionary-laboratory.github.io/TokenBrush)  
  Keywords: avatar, film, identity, style, video editing, view-consistent  
- **[MSESpace: Benchmarking Multi-Shot Video Editing](https://arxiv.org/abs/2612.10998v1)**  
  Authors: Jiayang Xu, Majun Zhang, Xiaoda Yang, Jinting Wang, Sashuai Zhou, Zehan Wang, Siyu Chen, Changhao Pan, Chenyuhao Wen, Fan Zhuo, Zhou Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10998v1.pdf) | [![GitHub](https://img.shields.io/github/stars/1339354001/MSESpace?style=social)](https://github.com/1339354001/MSESpace)  
  Keywords: benchmark, controllable, video editing  
- **[ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies](https://arxiv.org/abs/2612.10888v1)**  
  Authors: Yuanhong Zheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10888v1.pdf)  
  Keywords: physical, reference-guided, video editing  
- **[Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing](https://arxiv.org/abs/2612.10094v1)**  
  Authors: Yu Jiang, Xiangyu Li, Yunpeng Bai, Zhaomiao Guo, Qixing Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.10094v1.pdf)  
  Keywords: diffusion model, evaluation, trajectory, video diffusion, video editing, video synthesis  
- **[Recover, Then Reinforce: Post-Training Distilled World Models for Long-Horizon Interaction](https://arxiv.org/abs/2612.09450v1)**  
  Authors: Chuyang Ke, Nikhil Vemuri, Kuangxiao Gu, Gabriele Serussi, Kfir Aberman, Noam Malali, Chaim Baskin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.09450v1.pdf)  
  Keywords: autoregressive, autoregressive video, distillation, interactive, trajectory, video to video, video world model, video-to-video, world model  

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
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v2)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v2.pdf)  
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

*Showing the latest 50 out of 174 papers*

- **[ArchaeoRestore: 3D Archaeological Restoration via Text-Guided Video Generation](https://arxiv.org/abs/2612.18421v1)**  
  Authors: Yiming Du, Xuqin Wang, Yang Bai, Tao Wu, Zihao Zhu, Jianfei LI, Riccardo Marin, Gitta Kutyniok, David Rügamer  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18421v1.pdf)  
  Keywords: evaluation, video generation, video restoration  
- **[RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158v1)**  
  Authors: Taiquan Chen, Chunshi Wang, Yawei Luo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.15158v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://ubinaroy.tech/RePhase-Forcing)  
  Keywords: autoregressive, autoregressive video, denoising, dynamics, identity, layout, long video, minute-long, video diffusion, video generation  
- **[From Local Scores to Local Laws: Limits and Guarantees of Temporal Locality in Video Diffusion](https://arxiv.org/abs/2612.14941v1)**  
  Authors: Junwei Su, Xingyu Xia, Shan Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14941v1.pdf)  
  Keywords: autoregressive, denoising, long video, video diffusion  
- **[PAD-WAM: Predict As Needed in World Action Model](https://arxiv.org/abs/2612.14844v1)**  
  Authors: Jun Sun, Hao Guo, Wanjun Cao, Jiaao Li, Yunfeng Wu, Ning Liu, Liang Dong, Liwei Xu, Juncheng Guo, Hongyin Zhang, Shangke Lyu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.14844v1.pdf)  
  Keywords: denoising, distillation, efficient, video generation  
- **[Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3](https://arxiv.org/abs/2612.13358v1)**  
  Authors: Zhonghao Dai, Yunfeng Wu, Songhua Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13358v1.pdf)  
  Keywords: denoising, image to video, image-to-video, layout, sparse attention, streaming, text to video, text-to-video, video editing, video generation, video to video, video-to-video  
- **[JanusWorld: Your World Generator is Also a World Memorizer](https://arxiv.org/abs/2612.13205v1)**  
  Authors: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Shengbin Guo, Shaofeng Zhang, Qi Fan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13205v1.pdf)  
  Keywords: denoising, diffusion transformer, video diffusion, video diffusion transformer  
- **[Trajectory-Aware Precision Scheduling for FP4 Attention in Video Diffusion Transformers](https://arxiv.org/abs/2612.13017v1)**  
  Authors: Jingru Li, Zhi Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.13017v1.pdf)  
  Keywords: denoising, trajectory, video diffusion  
- **[StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation](https://arxiv.org/abs/2612.12344v1)**  
  Authors: Qirui Chen, Lunjie Zhu, Yumeng Zhang, Jun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12344v1.pdf)  
  Keywords: acceleration, audio-video generation, denoising, joint audio-video, sparse attention, video diffusion, video generation  
- **[Plan2Stream: Real-Time Long Audio-Video Generation with Continuous Planning](https://arxiv.org/abs/2612.12018v1)**  
  Authors: Lin Zhao, Xinru Jiang, Zhengang Li, Hyeonho Jeong, Hongwu Peng, Haoran You, Ohiremen Dibua, Yan Kang, Xue Lin, Yifan Gong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.12018v1.pdf)  
  Keywords: audio-video generation, denoising, layout, streaming, video generation  
- **[Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706v1)**  
  Authors: Zixiang Zhao, Yanfei Gong, Hyojun Go, Ping Liu, Konrad Schindler  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.11706v1.pdf)  
  Keywords: denoising, dynamics, efficient, physical, physical plausibility, physics, trajectory, video generation, world model  

### World Models & Simulation

*Showing the latest 50 out of 263 papers*

- **[Action-Conditioned Video World Model as a Generalist Robotic Data Platform](https://arxiv.org/abs/2612.18985v1)**  
  Authors: Weiyang Jin, Haoyu Wu, Songchun Zhang, Jun-hao Zhuang, Yaowei Li, Zihan Su, Yuming Li, Haoran Li, Xinyu Lian, Xiaoxiao Ma, Sihan Xu, Shuai Liu, Haoyang Huang, Zeyue Xue, Nan Duan, Xihui Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18985v1.pdf)  
  Keywords: action-conditioned, evaluation, trajectory, video world model, world model  
- **[From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661v1)**  
  Authors: Andrija Petrović, Miloš Milićević, Emilija Stevanović, Vasilije Todorović, Andreja Andrejić  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18661v1.pdf)  
  Keywords: audio-driven, autoregressive, avatar, interactive, talking head, video diffusion  
- **[DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation](https://arxiv.org/abs/2612.18615v1)**  
  Authors: Xiaoxi Liang, Yishan Huang, Jiasheng Zhang, Renlong Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.18615v1.pdf)  
  Keywords: autoregressive, autoregressive video, distillation, game, interactive, streaming, video generation  
- **[DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162v1)**  
  Authors: Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17162v1.pdf)  
  Keywords: distillation, dynamics, game, multi-view video, physical, video generation, world model  
- **[Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126v1)**  
  Authors: Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17126v1.pdf) | [![GitHub](https://img.shields.io/github/stars/stephecw/JoLI?style=social)](https://github.com/stephecw/JoLI)  
  Keywords: architecture, autonomous driving, driving, driving world model, trajectory, video generation, world model  
- **[DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)**  
  Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.17071v1.pdf)  
  Keywords: benchmark, controllable, driving, driving world model, evaluation, interactive, multi-view video, simulation, video generation, world model  
- **[PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990v2)**  
  Authors: Jiaxing Yu, Dongyang Ren, Yishuo Xu, Xiaoyu Zhan, Dongjie Fu, Xiaohong Zhang, Yuanqi Li, Jie Guo, Yanwen Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16990v2.pdf)  
  Keywords: interactive, video generation  
- **[Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models](https://arxiv.org/abs/2612.16972v1)**  
  Authors: Jiayi Zhou, Zuntao Liu, Xiuying Wang, Sifeng Shang, Chenyu Lin, Kaiyang Zhou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16972v1.pdf)  
  Keywords: video world model, world model  
- **[When Good Plans Rank Low: A Geometry-Guided Planner for Visual World Models](https://arxiv.org/abs/2612.16738v1)**  
  Authors: Dongquan Zheng, Haowen Shi, Tengfei Shao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16738v1.pdf)  
  Keywords: simulation, visual world model, world model  
- **[CultureSim: Diverse Cultural Visual Generation via Perspective Simulation](https://arxiv.org/abs/2612.16032v1)**  
  Authors: Tianci Wu, Xiaolin Chen, Jinxin Guo, Han Liu, Yinwei Wei, Huaiwen Zhang, Mong-Li Lee, Wynne Hsu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2612.16032v1.pdf)  
  Keywords: simulation, video generation  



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
