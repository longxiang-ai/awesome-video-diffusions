# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-video-diffusions/)**: an interactive paper map, monthly trends, topic network, co-author network and author rankings of every tracked paper.

> Last Update: 2026-11-28 06:33:13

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

- [3D-aware Video Generation](#3d-aware-video-generation) (56 papers) - Video generation with 3D awareness, multi-view consistency, and 4D content creation
- [Applications](#applications) (190 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (381 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (49 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (323 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (46 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (74 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (241 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (135 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (279 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (322 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (119 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (85 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (22 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (177 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (246 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

*Showing the latest 50 out of 56 papers*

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
- **[FastFrames: Video Generation at Interactive Latency](https://arxiv.org/abs/2611.23226v1)**  
  Authors: Gene Chou, Guandao Yang, Fujun Luan, Lars Mescheder, Wei Dong, Stephan Richter, Vladlen Koltun  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23226v1.pdf)  
  Keywords: autoregressive, autoregressive video, camera-conditioned, interactive, physics, video diffusion, video generation  
- **[JVT: Just Video Transformer makes pixel-space video diffusion simple](https://arxiv.org/abs/2611.18549v1)**  
  Authors: Jianjun Zhou, Hua Geng, Haoyu Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18549v1.pdf)  
  Keywords: camera-conditioned, dit, style, video diffusion  
- **[Spatial Foundry: A Multimodal Dataset for Spatial Intelligence](https://arxiv.org/abs/2611.17318v1)**  
  Authors: Ethan Lin, Yang Song  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.17318v1.pdf)  
  Keywords: camera motion, camera-conditioned, interactive, video generation, world model  
- **[Track4D: Representing Dense 3D Tracking for Video Diffusion Models](https://arxiv.org/abs/2611.15287v1)**  
  Authors: Yushi Lan, Zeren Jiang, Kelvin Li, Xingang Pan, Chuanxia Zheng, Andrea Vedaldi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.15287v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://nirvanalan.github.io/projects/track4d)  
  Keywords: dynamic 3d, video diffusion  
- **[ACROSSVAM3.0: Resource-Bounded 4D Scene Construction and Adaptive Surface Association](https://arxiv.org/abs/2611.11825v1)**  
  Authors: Nan Wu, Hong Yee Hung  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11825v1.pdf)  
  Keywords: identity, novel view, video generation  

### Applications

*Showing the latest 50 out of 190 papers*

- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: embodied, physical, video generation, video prediction, world model  
- **[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130v1)**  
  Authors: Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34130v1.pdf)  
  Keywords: benchmark, embodied, evaluation, physical, physical plausibility, robotics, video generation, world model  
- **[DuoWM:Integrating Dual 6-DoF Visual Flows into Action-Conditioned Drone World Model](https://arxiv.org/abs/2611.33779v1)**  
  Authors: Zixuan Li, Kangyao Huang, Meng Xu, Wan Tian, Xiaoyu Tang, Jinge Sun, Yingliang Yao, He Chen, Lingzhong Meng, Yunzhi Xue, Jingyu Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33779v1.pdf)  
  Keywords: action-conditioned, camera trajectory, dynamics, game, trajectory, video world model, world model  
- **[ScanAR: Parallel Row-Scan Decoding for Efficient Image Generation in Unified Autoregressive Models](https://arxiv.org/abs/2611.33761v1)**  
  Authors: Jingen Qu, Xi Chen, Yingbo Tang, Xinghang Li, Tao Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33761v1.pdf)  
  Keywords: acceleration, autoregressive, efficient, embodied, robotics, video generation  
- **[DualCast: Dual-Image Conditioned Diffusion Transformers for Digital Human E-Commerce Video Generation](https://arxiv.org/abs/2611.33734v1)**  
  Authors: Lifan Jiang, Yifan Huang, Jixuan Zhang, Peifeng Wang, Yuying Ma, Dehai Zhao, Deng Cai, Boxi Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33734v1.pdf)  
  Keywords: camera control, camera trajectory, digital human, evaluation, game, trajectory, video generation  
- **[Playfulness as Feedback for Agentic Game Development](https://arxiv.org/abs/2611.33457v1)**  
  Authors: Weijia Mao, Kevin Qinghong Lin, Zhen Fang, Danze Chen, Dongxing Mao, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33457v1.pdf) | [![GitHub](https://img.shields.io/github/stars/showlab/Play2Evolve?style=social)](https://github.com/showlab/Play2Evolve)  
  Keywords: game, interactive, video generation  
- **[RePix-VFI: Re-rendering Observed Pixels for Video Frame Interpolation with Generative Priors from One-Step Diffusion](https://arxiv.org/abs/2611.33016v1)**  
  Authors: Dayeon Kim, Jeonghyeok Do, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33016v1.pdf)  
  Keywords: benchmark, diffusion model, film, frame interpolation, keyframe, video diffusion, video frame interpolation  
- **[Contact Geometry for Generative Models: An Unbalanced Optimal Transport Formulation](https://arxiv.org/abs/2611.32547v1)**  
  Authors: Andrea Testa, Søren Hauberg, Andras Gabor Kupcsik, Tamim Asfour, Leonel Rozo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32547v1.pdf)  
  Keywords: dynamics, medical, robotics, video generation  
- **[OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution](https://arxiv.org/abs/2611.32473v1)**  
  Authors: Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32473v1.pdf)  
  Keywords: action-conditioned, autonomous driving, benchmark, camera control, diffusion model, driving, image to video, image-to-video, robotics, video diffusion, video generation  
- **[EffectWAM: Learning Action-Grounded Effects for Robot Manipulation](https://arxiv.org/abs/2611.32053v2)**  
  Authors: Yuan Zhang, Hao Cui, Jingfei Ni, Meiyi Wang, Xin Nie, Chi Liu, Wenjie Xu, Lin Gao, Hao Li, Xianhe Zhang, Jiajia Wu, Diyuan Liu, Jia Pan, Chao Ji  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32053v2.pdf)  
  Keywords: embodied, evaluation, flow matching, video synthesis  

### Architecture & Efficiency

*Showing the latest 50 out of 381 papers*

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
- **[TORE: Token-Wise Taylor Order Selection via Decomposed Residual Error Estimation for Diffusion Acceleration](https://arxiv.org/abs/2611.34261v1)**  
  Authors: Lei Tang, Baoquan Zhang, Yakun Zhang, Yunming Ye  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34261v1.pdf)  
  Keywords: acceleration, denoising, evaluation, video generation  
- **[SPARC: Geometry-Guided Attention Pruning for Long-Horizon Camera-Controlled Video Generation](https://arxiv.org/abs/2611.34064v1)**  
  Authors: Zesong Yang, Weikai Chen, Liyuan Cui, Yuan Li, Jiaxin Huang, Lutao Jiang, Runze Zhang, Yingda Yin, Xiaoyang Huang, Kai Yan, Keyang Luo, Xin Wang, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34064v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zju3dv.github.io/SPARC)  
  Keywords: camera control, distillation, video diffusion, video generation  
- **[Understanding Diffusion Acceleration: Methods, Trade-Offs, and Open Questions](https://arxiv.org/abs/2611.34056v1)**  
  Authors: Xiaofeng Mao, Fu-yun Wang, Le Zhuo, Zhengkai Jiang, Shaohao Rui, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34056v1.pdf)  
  Keywords: acceleration, distillation, interactive, streaming, trajectory, video synthesis  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: diffusion transformer, latent video, long video, video generation, video prediction  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v1)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v1.pdf)  
  Keywords: consistency distillation, denoising, distillation, efficient, trajectory, video generation, video prediction  
- **[ScanAR: Parallel Row-Scan Decoding for Efficient Image Generation in Unified Autoregressive Models](https://arxiv.org/abs/2611.33761v1)**  
  Authors: Jingen Qu, Xi Chen, Yingbo Tang, Xinghang Li, Tao Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33761v1.pdf)  
  Keywords: acceleration, autoregressive, efficient, embodied, robotics, video generation  
- **[JetDiffusion: Pushing the Speed Limits of Video Generation with NVFP4 Sparse Attention](https://arxiv.org/abs/2611.33268v1)**  
  Authors: Yulun Wu, Zihan Min, Minshen Zhang, Kaiqin Kong, Ji Xie, Will Lin, Junda Chen, Wenxuan Tan, Aryan Kumar, Loay Rashid, Qingyu Yin, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33268v1.pdf)  
  Keywords: denoising, distillation, sparse attention, video generation  

### Audio & Multi-modal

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
- **[VibeVideoBench: Evaluating Multimodal Agents on Code-Driven Video Generation](https://arxiv.org/abs/2610.35864v2)**  
  Authors: Muxi Diao, Wenbin Xu, Lele Yang, Xuyang Ma, Yuzhe Chen, Jiankang Chen, Kaiyu Jiang, Changyi Liu, Haoyu Zhang, Hongyi Fu, Jianxiong Wang, Tianke Zhang, Haonan Fan, Yingxin Li, Bingyi Li, Xu Wang, Xuanyu Zheng, Bin Wen, Tingting Gao, Han Li, Wentao Zhang, Weiran Xu, Kongming Liang, Zhanyu Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.35864v2.pdf)  
  Keywords: benchmark, evaluation, game, sound, video generation  
- **[AudioLift: Audio-Driven Single Image to Full-Head Gaussian Avatar via Multi-view Video Generation](https://arxiv.org/abs/2610.31747v1)**  
  Authors: Zhuoyuan Jiang, Weijie Lyu, Xiaoyuan Wang, Tiancheng Shen, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.31747v1.pdf)  
  Keywords: audio-driven, audio-driven avatar, avatar, multi-view video, multi-view video generation, talking avatar, video generation  

### Controllable Generation

*Showing the latest 50 out of 323 papers*

- **[AnyCam: Anything Can Represent Camera for Video Generation](https://arxiv.org/abs/2611.34944v1)**  
  Authors: Weijie Lyu, Zhixin Shu, Yuntian Ke, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34944v1.pdf)  
  Keywords: camera control, camera trajectory, diffusion model, dynamics, layout, streaming, trajectory, video diffusion, video generation  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: autoregressive, avatar, controllable, distillation, dynamics, motion control, portrait animation, streaming, video diffusion  
- **[WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730v1)**  
  Authors: Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados, Zike Wu, Xiyang Tan, Shenyifan Lu, Rafael Bischof, Bernd Bickel, Renjie Liao, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34730v1.pdf)  
  Keywords: controllable, dynamics, interactive, physical, physics, streaming, streaming video generation, video generation  
- **[Beyond Pose Control: Anatomically Consistent Ultrasound Video Generation](https://arxiv.org/abs/2611.34622v1)**  
  Authors: Yue Zhou, Fangxu Han, Tony Danjun Wang, Nassir Navab, Yuan Bi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34622v1.pdf)  
  Keywords: layout, physics, video generation  
- **[SceneDesigner++: A Unified 9-DoF Pose Control Framework for T2I and T2V Generation](https://arxiv.org/abs/2611.34461v1)**  
  Authors: Xincheng Shuai, Zhenyuan Qin, Henghui Ding, Dacheng Tao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34461v1.pdf)  
  Keywords: benchmark, camera control, camera motion, t2v, text to video, text-to-video  
- **[ProxyGenBench: Benchmarking Proxy-Guided Video Generation](https://arxiv.org/abs/2611.34457v1)**  
  Authors: Zhenchen Tang, Haolin Lu, Songlin Yang, Xiaotong Zhao, Ran Zhang, Bo Peng, Shuai Li, Haotian Fan, Haobin Zhong, Yanni Zhang, Songlian Li, Ning Zhang, Xun Gao, Alan Zhao, Jing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34457v1.pdf)  
  Keywords: evaluation, layout, video generation  
- **[VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation](https://arxiv.org/abs/2611.34237v1)**  
  Authors: Xuanyu Zheng, Luoyuan Zhang, Yancheng Long, Haoyang Xu, Muxi Diao, Yuzhe Chen, Kaiyu Jiang, Bin Wen, Tingting Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34237v1.pdf)  
  Keywords: trajectory, video generation  
- **[SPARC: Geometry-Guided Attention Pruning for Long-Horizon Camera-Controlled Video Generation](https://arxiv.org/abs/2611.34064v1)**  
  Authors: Zesong Yang, Weikai Chen, Liyuan Cui, Yuan Li, Jiaxin Huang, Lutao Jiang, Runze Zhang, Yingda Yin, Xiaoyang Huang, Kai Yan, Keyang Luo, Xin Wang, Hujun Bao, Zhaopeng Cui  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34064v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zju3dv.github.io/SPARC)  
  Keywords: camera control, distillation, video diffusion, video generation  
- **[Understanding Diffusion Acceleration: Methods, Trade-Offs, and Open Questions](https://arxiv.org/abs/2611.34056v1)**  
  Authors: Xiaofeng Mao, Fu-yun Wang, Le Zhuo, Zhengkai Jiang, Shaohao Rui, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34056v1.pdf)  
  Keywords: acceleration, distillation, interactive, streaming, trajectory, video synthesis  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v1)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v1.pdf)  
  Keywords: consistency distillation, denoising, distillation, efficient, trajectory, video generation, video prediction  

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

*Showing the latest 50 out of 74 papers*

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
- **[HandWorldBench: A Unified Benchmark for Hand-Centric World Models](https://arxiv.org/abs/2611.24731v2)**  
  Authors: Zhaolu Wang, Jiacheng Xu, Lihong Wang, Shuqing Wang, Jianjie Fang, Ziyou Wang, Xvyuan Liu, Rongze Tang, Yiding Ma, Xin Zhang, Jiawei Chen, Wei Wu, Chen Gao, Yong Li, Zhibo Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.24731v2.pdf)  
  Keywords: benchmark, embodied, evaluation, image to video, image-to-video, physical, physical consistency  
- **[Every Query Routes Itself: Accelerating Video Diffusion Transformers with Per-Query Routed Sparse Attention](https://arxiv.org/abs/2611.24479v1)**  
  Authors: Zhen Huang, Shuwei Li, Ruizhe Yao, Xinrui Chen, Danyi Liu, Haoyuan Liang, Zhiyu Ye, Qiuyan Sun, Bingwei Chen, Yiyuan Li, Xu Zhou, Haohuan Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.24479v1.pdf)  
  Keywords: denoising, image to video, image-to-video, sparse attention, t2v, text to video, text-to-video, video diffusion  
- **[PhysResponse: Probing the Physics of Video Generation with Controlled Interventions](https://arxiv.org/abs/2611.24419v1)**  
  Authors: Yuhan Li, Shuran Zhang, Haixin Tian, Baonuo Rao, Weipeng Li, Yujia Hou, Zhenyu Wang, Zijun Wang, Luoyang Lin, Lijing Luo, Jiehui Huang, Kaiyuan Yang, Jingbin Tan, Panwen Hu, Xiaodan Liang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.24419v1.pdf)  
  Keywords: benchmark, dynamics, evaluation, image to video, image-to-video, physical, physical plausibility, physics, video generation  

### Long Video Generation

*Showing the latest 50 out of 241 papers*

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
- **[StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290v1)**  
  Authors: Modi Jin, Xuying Zhang, Yijing Guo, Haoran Li, Yanwen Ma, Jing Wang, Chenyu Ge, Ming-Ming Cheng, Haoyang Huang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34290v1.pdf)  
  Keywords: identity, long video, video generation  
- **[Understanding Diffusion Acceleration: Methods, Trade-Offs, and Open Questions](https://arxiv.org/abs/2611.34056v1)**  
  Authors: Xiaofeng Mao, Fu-yun Wang, Le Zhuo, Zhengkai Jiang, Shaohao Rui, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34056v1.pdf)  
  Keywords: acceleration, distillation, interactive, streaming, trajectory, video synthesis  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: diffusion transformer, latent video, long video, video generation, video prediction  
- **[ScanAR: Parallel Row-Scan Decoding for Efficient Image Generation in Unified Autoregressive Models](https://arxiv.org/abs/2611.33761v1)**  
  Authors: Jingen Qu, Xi Chen, Yingbo Tang, Xinghang Li, Tao Kong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33761v1.pdf)  
  Keywords: acceleration, autoregressive, efficient, embodied, robotics, video generation  

### Personalization & Customization

*Showing the latest 50 out of 135 papers*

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
- **[MOZAIC: An Audio-Video Deepfake Benchmark for Telling What Is Fake](https://arxiv.org/abs/2611.31301v2)**  
  Authors: Shaina Raza, Mohamed Hafez, Ahmed Y. Radwan, Khalid Elgazzar, Kathryn Hume  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31301v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vectorinstitute.github.io/mozaic)  
  Keywords: benchmark, identity, video diffusion  
- **[Learning How a Body Moves: Few-Shot Body Inference for Visual World Models of Animated Characters](https://arxiv.org/abs/2611.28842v1)**  
  Authors: Amarnath R  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28842v1.pdf)  
  Keywords: benchmark, dynamics, few-shot, visual world model, world model  
- **[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v2)**  
  Authors: Chendong Xiang, Chengwen Zhang, Ruowen Zhao, Zeyuan Wang, Shuhe Huang, Rongxu Cui, Min Zhao, Fan Bao, Hengkai Tan, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28732v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://entangle-robotics.github.io)  
  Keywords: identity, robotics, trajectory, video generation, video to video, video-to-video  
- **[RecallWorld: Episodic Memory for Persistent Embodied Video World Models](https://arxiv.org/abs/2611.28666v1)**  
  Authors: Sarosij Bose, Gitika Karumuri, Chenqi Li, Allen Tu, Srikumar Sastry, Mellon Zhang, Avinash Ravichandran, Alexander Schwing, Konstantinos Karydis, Amit K. Roy Chowdhury  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28666v1.pdf)  
  Keywords: embodied, identity, video world model, world model  

### Physical Understanding

*Showing the latest 50 out of 279 papers*

- **[AnyCam: Anything Can Represent Camera for Video Generation](https://arxiv.org/abs/2611.34944v1)**  
  Authors: Weijie Lyu, Zhixin Shu, Yuntian Ke, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34944v1.pdf)  
  Keywords: camera control, camera trajectory, diffusion model, dynamics, layout, streaming, trajectory, video diffusion, video generation  
- **[LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies](https://arxiv.org/abs/2611.34940v1)**  
  Authors: Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng, Shengping Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34940v1.pdf)  
  Keywords: autoregressive, avatar, controllable, distillation, dynamics, motion control, portrait animation, streaming, video diffusion  
- **[WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730v1)**  
  Authors: Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados, Zike Wu, Xiyang Tan, Shenyifan Lu, Rafael Bischof, Bernd Bickel, Renjie Liao, Peter Yichen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34730v1.pdf)  
  Keywords: controllable, dynamics, interactive, physical, physics, streaming, streaming video generation, video generation  
- **[Beyond Pose Control: Anatomically Consistent Ultrasound Video Generation](https://arxiv.org/abs/2611.34622v1)**  
  Authors: Yue Zhou, Fangxu Han, Tony Danjun Wang, Nassir Navab, Yuan Bi  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34622v1.pdf)  
  Keywords: layout, physics, video generation  
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: embodied, physical, video generation, video prediction, world model  
- **[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130v1)**  
  Authors: Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34130v1.pdf)  
  Keywords: benchmark, embodied, evaluation, physical, physical plausibility, robotics, video generation, world model  
- **[DuoWM:Integrating Dual 6-DoF Visual Flows into Action-Conditioned Drone World Model](https://arxiv.org/abs/2611.33779v1)**  
  Authors: Zixuan Li, Kangyao Huang, Meng Xu, Wan Tian, Xiaoyu Tang, Jinge Sun, Yingliang Yao, He Chen, Lingzhong Meng, Yunzhi Xue, Jingyu Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33779v1.pdf)  
  Keywords: action-conditioned, camera trajectory, dynamics, game, trajectory, video world model, world model  
- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: camera control, camera motion, controllable, interactive, novel view, physical, video generation, video world model, view-consistent, world model  
- **[DreamTour: Layout Steering for Training-Free World Exploration](https://arxiv.org/abs/2611.33378v1)**  
  Authors: Srikumar Sastry, Meher Gitika Karumuri, Chenqi Li, Sarosij Bose, Mellon Zhang, Allen Tu, Ziyang Long, Yen-Liang Lin, Alexander Schwing, Nathan Jacobs  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33378v1.pdf)  
  Keywords: camera control, camera motion, denoising, dynamics, layout, trajectory, video diffusion  
- **[iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction](https://arxiv.org/abs/2611.33141v1)**  
  Authors: Vansh Kapoor, Max Sobol Mark, Sreyas Venkataraman, Max Simchowitz, Aviral Kumar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33141v1.pdf)  
  Keywords: denoising, dynamics, efficient, evaluation, flow matching, video generation  

### Surveys & Benchmarks

*Showing the latest 50 out of 322 papers*

- **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)**  
  Authors: Shaoteng Liu, Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34907v1.pdf)  
  Keywords: autoregressive, autoregressive video, benchmark, identity, interactive, long video, one-shot, video generation  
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
- **[ProxyGenBench: Benchmarking Proxy-Guided Video Generation](https://arxiv.org/abs/2611.34457v1)**  
  Authors: Zhenchen Tang, Haolin Lu, Songlin Yang, Xiaotong Zhao, Ran Zhang, Bo Peng, Shuai Li, Haotian Fan, Haobin Zhong, Yanni Zhang, Songlian Li, Ning Zhang, Xun Gao, Alan Zhao, Jing Dong  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34457v1.pdf)  
  Keywords: evaluation, layout, video generation  
- **[TORE: Token-Wise Taylor Order Selection via Decomposed Residual Error Estimation for Diffusion Acceleration](https://arxiv.org/abs/2611.34261v1)**  
  Authors: Lei Tang, Baoquan Zhang, Yakun Zhang, Yunming Ye  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34261v1.pdf)  
  Keywords: acceleration, denoising, evaluation, video generation  
- **[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130v1)**  
  Authors: Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34130v1.pdf)  
  Keywords: benchmark, embodied, evaluation, physical, physical plausibility, robotics, video generation, world model  
- **[DualCast: Dual-Image Conditioned Diffusion Transformers for Digital Human E-Commerce Video Generation](https://arxiv.org/abs/2611.33734v1)**  
  Authors: Lifan Jiang, Yifan Huang, Jixuan Zhang, Peifeng Wang, Yuying Ma, Dehai Zhao, Deng Cai, Boxi Wu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33734v1.pdf)  
  Keywords: camera control, camera trajectory, digital human, evaluation, game, trajectory, video generation  
- **[iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction](https://arxiv.org/abs/2611.33141v1)**  
  Authors: Vansh Kapoor, Max Sobol Mark, Sreyas Venkataraman, Max Simchowitz, Aviral Kumar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33141v1.pdf)  
  Keywords: denoising, dynamics, efficient, evaluation, flow matching, video generation  
- **[RePix-VFI: Re-rendering Observed Pixels for Video Frame Interpolation with Generative Priors from One-Step Diffusion](https://arxiv.org/abs/2611.33016v1)**  
  Authors: Dayeon Kim, Jeonghyeok Do, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33016v1.pdf)  
  Keywords: benchmark, diffusion model, film, frame interpolation, keyframe, video diffusion, video frame interpolation  

### Text-to-Video Generation

*Showing the latest 50 out of 119 papers*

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
- **[MSBench: Benchmarking Script-Controlled Multi-Shot Text-to-Video Generation](https://arxiv.org/abs/2611.29417v1)**  
  Authors: Tao Huang, ZiHao Liang, Junhao Liu, Junzhe Li, Yuancheng Wei, Sifan Zuo, Beiming Yu, Taojin Liu, Zhuoyang Li, Bing Cao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29417v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://totalhuang.github.io/MSBench-page)  
  Keywords: benchmark, controllable, evaluation, style, t2v, text to video, text-to-video, video generation  
- **[Frequency-Synchronized Boundary Coupling for Training-Free Multi-Prompt Long Video Generation](https://arxiv.org/abs/2611.26098v1)**  
  Authors: Yipan Xu, Shuyong Gao, Jiyuan Fu, Keliang Yin, Jiayu Chen, Qianyu Guo, Yang Liu, Wenqiang Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26098v1.pdf)  
  Keywords: long video, text to video, text-to-video, video generation  
- **[Every Query Routes Itself: Accelerating Video Diffusion Transformers with Per-Query Routed Sparse Attention](https://arxiv.org/abs/2611.24479v1)**  
  Authors: Zhen Huang, Shuwei Li, Ruizhe Yao, Xinrui Chen, Danyi Liu, Haoyuan Liang, Zhiyu Ye, Qiuyan Sun, Bingwei Chen, Yiyuan Li, Xu Zhou, Haohuan Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.24479v1.pdf)  
  Keywords: denoising, image to video, image-to-video, sparse attention, t2v, text to video, text-to-video, video diffusion  

### Video Editing

*Showing the latest 50 out of 85 papers*

- **[Improving and Expanding Video Editing Capabilities Without Videos](https://arxiv.org/abs/2611.34941v1)**  
  Authors: Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34941v1.pdf)  
  Keywords: denoising, efficient, image to video, image-to-video, temporal consistency, video editing  
- **[PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics](https://arxiv.org/abs/2611.29184v1)**  
  Authors: Conghan Yue, Yuanjie Chen, Yunyan Xiao, Zeyu Peng, Xingsong Ye, Ya Gao, Yanglin Huang, WeiYao Zhang, Yue Han, Zhineng Chen, Yu-Gang Jiang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29184v1.pdf)  
  Keywords: benchmark, dynamics, physical, video editing  
- **[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v2)**  
  Authors: Chendong Xiang, Chengwen Zhang, Ruowen Zhao, Zeyuan Wang, Shuhe Huang, Rongxu Cui, Min Zhao, Fan Bao, Hengkai Tan, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28732v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://entangle-robotics.github.io)  
  Keywords: identity, robotics, trajectory, video generation, video to video, video-to-video  
- **[TOGO: Take One Image Editor, Get One Video Editor for Free](https://arxiv.org/abs/2611.28397v1)**  
  Authors: Yixuan Luo, Jose Caballero, Yanjing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28397v1.pdf)  
  Keywords: video editing  
- **[V2VFusion: Text-Controlled Video-to-Video Diffusion for Degradation-Aware Video Fusion](https://arxiv.org/abs/2611.27063v1)**  
  Authors: Jiajun Chen, Han Xu, Yunfei Huang, Zhuoya Zhang, Guangcan Liu, Jiayi Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.27063v1.pdf) | [![GitHub](https://img.shields.io/github/stars/ChenDoubleJ/V2VFusion?style=social)](https://github.com/ChenDoubleJ/V2VFusion)  
  Keywords: controllable, dynamics, video diffusion, video to video, video-to-video  
- **[PCRG: Training-Free Pruning and Caching of Reference Tokens for Video Generation](https://arxiv.org/abs/2611.22717v3)**  
  Authors: Siyuan Wang, Haoran Li, Yi Yue, Tak L. Fung, Quan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22717v3.pdf)  
  Keywords: benchmark, sparse attention, v2v, video diffusion, video generation  
- **[SurgCBVR: A Multi-Domain Benchmark for Content-Based Surgical Video-to-Video Retrieval](https://arxiv.org/abs/2611.23347v1)**  
  Authors: Mohammad Eslami, Mousa Moradi, Negin Ghamsarian, Nazlee Zebardast, Jennifer L Lindsey, Sophia Y. Wang, Lucia Sobrin, Rishi P Singh, Tobias Elze  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23347v1.pdf)  
  Keywords: benchmark, video to video, video-to-video  
- **[Motion-Aware Reward Modeling for Instruction-Guided Video Editing](https://arxiv.org/abs/2611.22495v1)**  
  Authors: Li Li, Xiangbo Gao, Bo Ni, Samyadeep Basu, Viet Dac Lai, Jing Shi, Seunghyun Yoon, Gang Wu, Yu Wang, Thien Huu Nguyen, Tyler Derr, Franck Dernoncourt, Zhengzhong Tu, Yue Zhao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.22495v1.pdf)  
  Keywords: distillation, dynamics, instruction-guided, temporal consistency, video editing  
- **[QASK-Edit: Adaptive Sparse Attention Across Queries and Key Sources for Efficient Video Editing](https://arxiv.org/abs/2611.20704v1)**  
  Authors: Hengrui Liu, Wenbo Xu, Ziqi Sheng, Wei lu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.20704v1.pdf)  
  Keywords: efficient, sparse attention, video editing, video generation  
- **[VIVID: A Visual Harness for Agentic Video Editing](https://arxiv.org/abs/2611.20688v1)**  
  Authors: Wenhan Yu, Zhaoxi Zhang, Zhilong Tan, Weikang Li, Lei Sha  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.20688v1.pdf)  
  Keywords: video editing  

### Video Inpainting & Completion

- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: embodied, physical, video generation, video prediction, world model  
- **[DeltaRAE: Derivative Tokenization for Long Video Generation](https://arxiv.org/abs/2611.33886v1)**  
  Authors: Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang, Lijun Yu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33886v1.pdf)  
  Keywords: diffusion transformer, latent video, long video, video generation, video prediction  
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v1)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v1.pdf)  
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
- **[Recoverability-Aware Evaluation of Diffusion Video Inpainting and Object Removal](https://arxiv.org/abs/2611.01578v2)**  
  Authors: Yanliang Qi, Jiacheng Ding, Cong Guo, Peihua Mai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.01578v2.pdf)  
  Keywords: evaluation, video diffusion, video inpainting  
- **[RynnWorld-Latent: A Cross-Embodiment World Model Conditioned on Universal Latent Actions](https://arxiv.org/abs/2610.36791v1)**  
  Authors: Haoyu Zhao, Yinzhou Tang, Zixuan Wang, Minghao Zhu, Dongchi Huang, Xingyue Zhao, Qin Zhao, Kehan Li, Siteng Huang, Xin Li, Zhenyu Zeng, Mingxiu Chen, Deli Zhao, Zhongyu Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.36791v1.pdf)  
  Keywords: controllable, dynamics, identity, simulation, video prediction, video world model, world model  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 177 papers*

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
- **[DriftWAM: Faster World-Action Models via Action-Aware Video Drifting](https://arxiv.org/abs/2611.33797v1)**  
  Authors: Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33797v1.pdf)  
  Keywords: consistency distillation, denoising, distillation, efficient, trajectory, video generation, video prediction  
- **[DreamTour: Layout Steering for Training-Free World Exploration](https://arxiv.org/abs/2611.33378v1)**  
  Authors: Srikumar Sastry, Meher Gitika Karumuri, Chenqi Li, Sarosij Bose, Mellon Zhang, Allen Tu, Ziyang Long, Yen-Liang Lin, Alexander Schwing, Nathan Jacobs  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33378v1.pdf)  
  Keywords: camera control, camera motion, denoising, dynamics, layout, trajectory, video diffusion  
- **[JetDiffusion: Pushing the Speed Limits of Video Generation with NVFP4 Sparse Attention](https://arxiv.org/abs/2611.33268v1)**  
  Authors: Yulun Wu, Zihan Min, Minshen Zhang, Kaiqin Kong, Ji Xie, Will Lin, Junda Chen, Wenxuan Tan, Aryan Kumar, Loay Rashid, Qingyu Yin, Hao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33268v1.pdf)  
  Keywords: denoising, distillation, sparse attention, video generation  
- **[iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction](https://arxiv.org/abs/2611.33141v1)**  
  Authors: Vansh Kapoor, Max Sobol Mark, Sreyas Venkataraman, Max Simchowitz, Aviral Kumar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33141v1.pdf)  
  Keywords: denoising, dynamics, efficient, evaluation, flow matching, video generation  
- **[RePix-VFI: Re-rendering Observed Pixels for Video Frame Interpolation with Generative Priors from One-Step Diffusion](https://arxiv.org/abs/2611.33016v1)**  
  Authors: Dayeon Kim, Jeonghyeok Do, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33016v1.pdf)  
  Keywords: benchmark, diffusion model, film, frame interpolation, keyframe, video diffusion, video frame interpolation  
- **[Residual Guidance for Real-Time Interactive Video Generation](https://arxiv.org/abs/2611.32820v1)**  
  Authors: NaHyeon Park, Kyeong-Hwan Moon, Youjin Jeon, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32820v1.pdf)  
  Keywords: denoising, interactive, streaming, video generation  
- **[LRQ-Cache: Compressing Feature Caches in Video Diffusion via Low-Rank Approximation and Quantization](https://arxiv.org/abs/2611.32345v1)**  
  Authors: Ruizhe Yao, Zhen Huang, Songpan Gao, Danyi Liu, Zijian Cao, Weijie Zheng, Haohuan Fu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32345v1.pdf)  
  Keywords: denoising, video diffusion  

### World Models & Simulation

*Showing the latest 50 out of 246 papers*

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
- **[Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288v1)**  
  Authors: Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang, Hanwei Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34288v1.pdf)  
  Keywords: embodied, physical, video generation, video prediction, world model  
- **[WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130v1)**  
  Authors: Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34130v1.pdf)  
  Keywords: benchmark, embodied, evaluation, physical, physical plausibility, robotics, video generation, world model  
- **[Understanding Diffusion Acceleration: Methods, Trade-Offs, and Open Questions](https://arxiv.org/abs/2611.34056v1)**  
  Authors: Xiaofeng Mao, Fu-yun Wang, Le Zhuo, Zhengkai Jiang, Shaohao Rui, Weijie Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.34056v1.pdf)  
  Keywords: acceleration, distillation, interactive, streaming, trajectory, video synthesis  
- **[DuoWM:Integrating Dual 6-DoF Visual Flows into Action-Conditioned Drone World Model](https://arxiv.org/abs/2611.33779v1)**  
  Authors: Zixuan Li, Kangyao Huang, Meng Xu, Wan Tian, Xiaoyu Tang, Jinge Sun, Yingliang Yao, He Chen, Lingzhong Meng, Yunzhi Xue, Jingyu Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33779v1.pdf)  
  Keywords: action-conditioned, camera trajectory, dynamics, game, trajectory, video world model, world model  
- **[VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591v1)**  
  Authors: Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33591v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://research.nvidia.com/labs/sil/projects/vivaworld)  
  Keywords: camera control, camera motion, controllable, interactive, novel view, physical, video generation, video world model, view-consistent, world model  
- **[Playfulness as Feedback for Agentic Game Development](https://arxiv.org/abs/2611.33457v1)**  
  Authors: Weijia Mao, Kevin Qinghong Lin, Zhen Fang, Danze Chen, Dongxing Mao, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33457v1.pdf) | [![GitHub](https://img.shields.io/github/stars/showlab/Play2Evolve?style=social)](https://github.com/showlab/Play2Evolve)  
  Keywords: game, interactive, video generation  
- **[PhysMend: Verification-Guided Program Refinement for Physics-Aware Video Generation](https://arxiv.org/abs/2611.32821v1)**  
  Authors: Meilong Xu, Ziyi Zhao, Bhagyashree Puranik, Shayda Moezzi, Yixiao Zhang, Kushan Thakkar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32821v1.pdf)  
  Keywords: physical, physical plausibility, physics, physics-aware, simulation, video generation  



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
