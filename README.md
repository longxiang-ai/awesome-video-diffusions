# Awesome Video Diffusions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of latest research papers, projects and resources related to Video Diffusion Models and Video Generation. Content is automatically updated daily.

🗺️ **[Explore the Paper Atlas](https://longxiang-ai.github.io/awesome-video-diffusions/)**: an interactive paper map, monthly trends, topic network, co-author network and author rankings of every tracked paper.

> Last Update: 2026-11-25 07:14:27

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
- [Applications](#applications) (189 papers) - Domain-specific applications of video diffusion models
- [Architecture & Efficiency](#architecture-&-efficiency) (388 papers) - Architectural innovations (DiT, UNet), flow matching, and training/inference efficiency
- [Audio & Multi-modal](#audio-&-multi-modal) (54 papers) - Audio-driven and multi-modal conditioned video generation
- [Controllable Generation](#controllable-generation) (322 papers) - Controllable video generation with motion, camera, pose, or layout guidance
- [Human & Character Animation](#human-&-character-animation) (48 papers) - Human-centric video generation including talking heads, dance, and character animation
- [Image-to-Video Generation](#image-to-video-generation) (74 papers) - Methods for animating still images into videos
- [Long Video Generation](#long-video-generation) (239 papers) - Generating temporally consistent long-form videos beyond short clips
- [Personalization & Customization](#personalization-&-customization) (141 papers) - Personalized video generation with custom subjects, identities, or styles
- [Physical Understanding](#physical-understanding) (277 papers) - Physics-aware video generation and dynamics modeling
- [Surveys & Benchmarks](#surveys-&-benchmarks) (319 papers) - Survey papers, benchmarks, and evaluation metrics for video generation
- [Text-to-Video Generation](#text-to-video-generation) (120 papers) - Foundation models and methods for generating videos from text prompts
- [Video Editing](#video-editing) (86 papers) - Diffusion-based video editing, style transfer, and manipulation
- [Video Inpainting & Completion](#video-inpainting-&-completion) (20 papers) - Video inpainting, completion, outpainting, and temporal prediction
- [Video Super-Resolution & Enhancement](#video-super-resolution-&-enhancement) (180 papers) - Video quality improvement, upscaling, restoration, and frame interpolation
- [World Models & Simulation](#world-models-&-simulation) (244 papers) - Video generation as world simulators and interactive environment generation



## Table of Contents

- [Categorized Papers](#categorized-papers)
- [Classic Papers](#classic-papers)
- [Open Source Projects](#open-source-projects)
- [Applications](#applications)
- [Tutorials & Blogs](#tutorials--blogs)





## Categorized Papers

### 3D-aware Video Generation

*Showing the latest 50 out of 56 papers*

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
- **[Video-Coder: Reinforcing Agentic Coding for Video Generation](https://arxiv.org/abs/2611.09894v1)**  
  Authors: Chaoyang Wang, Sicheng Gao, Junan Hu, Kunyang Li, Dongyang Chen, Yiyang Zhou, Huaxiu Yao, Yong Jae Lee, Radu Timofte, Yuzhang Shang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.09894v1.pdf)  
  Keywords: controllable, dynamic 3d, dynamics, interactive, temporal consistency, video generation  

### Applications

*Showing the latest 50 out of 189 papers*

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
- **[EffectWAM: Learning Action-Grounded Effects for Robot Manipulation](https://arxiv.org/abs/2611.32053v1)**  
  Authors: Yuan Zhang, Hao Cui, Jingfei Ni, Meiyi Wang, Xin Nie, Chi Liu, Wenjie Xu, Lin Gao, Hao Li, Xianhe Zhang, Jiajia Wu, Diyuan Liu, Jia Pan, Chao Ji  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32053v1.pdf)  
  Keywords: embodied, evaluation, flow matching, video synthesis  
- **[AdProducer: Towards Agentic Advertising Video Generation](https://arxiv.org/abs/2611.31466v1)**  
  Authors: Kunyang Li, Chaoyang Wang, Mubarak Shah, Yuzhang Shang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31466v1.pdf)  
  Keywords: advertising, creative, video generation  
- **[CineAct: Interaction-State Agents for Playable, Branching Film Generation](https://arxiv.org/abs/2611.30613v1)**  
  Authors: Junyan Lin, Jianqi Ma, Shujie Duan, Hanxin Zhu, Zhihao Hu, Jinming Liu, Shuai Li, Jun Zhang, Xin Jin, Chang Wen Chen, Weidong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30613v1.pdf)  
  Keywords: benchmark, film, film generation, interactive, layout, video generation  
- **[AxE: Benchmarking Agent-Environment Generalization of Video World Models via Grounded Events](https://arxiv.org/abs/2611.30120v1)**  
  Authors: Haiyu Xu, Yiyang Chen, Jiayi Zhou, Jiaming Ji, Juntao Dai, Yaodong Yang, Boyuan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30120v1.pdf)  
  Keywords: benchmark, embodied, evaluation, physical, physical plausibility, video generation, world model  
- **[Self-Refining VLA Sampling](https://arxiv.org/abs/2611.29383v1)**  
  Authors: Jeff Duan, Arjun Sharma, Jennifer Cruden, Vansh Tibrewal  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29383v1.pdf)  
  Keywords: robotics, video generation  
- **[TesseraFlow: Scalable Video Diffusion for Dynamic Medical Imaging Inverse Problems](https://arxiv.org/abs/2611.29099v1)**  
  Authors: Atakan Topcu, Mohammadhossein Momeni, Alfredo De Goyeneche, Michael Lustig  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29099v1.pdf)  
  Keywords: latent video, medical, video diffusion  
- **[XShot: Cross-Shot Video Object Insertion from a Reference Video](https://arxiv.org/abs/2611.28942v1)**  
  Authors: Bangxun Tang, Chen Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28942v1.pdf)  
  Keywords: diffusion transformer, film, keyframe, one-shot, video diffusion, video diffusion transformer  

### Architecture & Efficiency

*Showing the latest 50 out of 388 papers*

- **[iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction](https://arxiv.org/abs/2611.33141v1)**  
  Authors: Vansh Kapoor, Max Sobol Mark, Sreyas Venkataraman, Max Simchowitz, Aviral Kumar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33141v1.pdf)  
  Keywords: denoising, dynamics, efficient, evaluation, flow matching, video generation  
- **[TokenMatte: Unlocking T2V Diffusion Priors for Pixel-Native Video Matting](https://arxiv.org/abs/2611.32675v1)**  
  Authors: Zanyi Wang, Dengyang Jiang, Fengfei Yu, Shilong Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32675v1.pdf)  
  Keywords: dit, t2v, text to video, text-to-video, video diffusion, video dit  
- **[Sol$^{3}$: Accelerating Video Diffusion for Free via Hierarchical Sparse Attention Routing](https://arxiv.org/abs/2611.32562v1)**  
  Authors: Guoxin Fan, Weilun Feng, Chuanguang Yang, Mingqiang Wu, Xiaokun Liu, Jitao Lu, Zhulin An, Libo Huang, Boyu Diao, Di Gao, Yongjun Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32562v1.pdf) | [![GitHub](https://img.shields.io/github/stars/FofGofx/sol3?style=social)](https://github.com/FofGofx/sol3)  
  Keywords: simulation, sparse attention, video diffusion, video generation, world simulation  
- **[EffectWAM: Learning Action-Grounded Effects for Robot Manipulation](https://arxiv.org/abs/2611.32053v1)**  
  Authors: Yuan Zhang, Hao Cui, Jingfei Ni, Meiyi Wang, Xin Nie, Chi Liu, Wenjie Xu, Lin Gao, Hao Li, Xianhe Zhang, Jiajia Wu, Diyuan Liu, Jia Pan, Chao Ji  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32053v1.pdf)  
  Keywords: embodied, evaluation, flow matching, video synthesis  
- **[Cheap Memory Costs Future Compute: Co-Designing Persistent KV and GPU Execution for Efficient Streaming Video Diffusion](https://arxiv.org/abs/2611.31892v1)**  
  Authors: Jian Yang, Zhizhuo Kou, Qiyuan Zhu, Han Chen, Sirui Han, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31892v1.pdf)  
  Keywords: denoising, distillation, dit, efficient, streaming, video diffusion  
- **[GeoMVGen: Joint Appearance-Geometry Modeling for Multi-View Video Generation in Robotic Manipulation](https://arxiv.org/abs/2611.31689v1)**  
  Authors: Qiaoqiao Jia, Guile Wu, Dongfeng Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31689v1.pdf)  
  Keywords: controllable, diffusion transformer, multi-view video, multi-view video generation, video diffusion, video diffusion transformer, video generation  
- **[On-Policy Codec Distillation for Efficient All-in-One Video Generation](https://arxiv.org/abs/2611.31184v1)**  
  Authors: Boyang Wang, Kevin Blackburn-Matzen, Oindrila Saha, Matheus Gadelha, Zezhou Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31184v1.pdf)  
  Keywords: denoising, diffusion model, distillation, dit, efficient, identity, video diffusion, video generation  
- **[Analyzing and Improving FlowMap Distillation of Autoregressive Video Models](https://arxiv.org/abs/2611.31164v1)**  
  Authors: Yong-Hyun Park, Guande He, Joon Hyeok Kim, Hansheng Chen, Kaifan Yu, Chaoqi Luo, Xun Huang, Jiatao Gu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31164v1.pdf)  
  Keywords: autoregressive, autoregressive video, consistency distillation, denoising, distillation, video generation  
- **[World Models as Native Latent Action Models](https://arxiv.org/abs/2611.30898v1)**  
  Authors: Qinyue Li, Weijie Qiao, Qingyi Tao, Zerui Gong, Zhe Yang, Quanzhou Li, Taolin Zhang, Jinglin He, Zhonghua Wu, Chen Change Loy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30898v1.pdf)  
  Keywords: benchmark, diffusion transformer, dynamics, leaderboard, video diffusion, video diffusion transformer, world model  
- **[Draft Forcing: Target-guided Speculative Drafting and Learned Verifier for Autoregressive Video Generation](https://arxiv.org/abs/2611.30328v1)**  
  Authors: Chenkai Xu, Yuji Ren, Zihui Liu, Yijie Jin, Yuhao Shen, Xin Wang, Yajing Chen, Keyang Luo, Shengju Qian, Litong Gong, Tiezheng Ge, Zhijie Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30328v1.pdf)  
  Keywords: autoregressive, autoregressive video, dit, streaming, trajectory, video diffusion, video generation  

### Audio & Multi-modal

*Showing the latest 50 out of 54 papers*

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

*Showing the latest 50 out of 322 papers*

- **[RePix-VFI: Re-rendering Observed Pixels for Video Frame Interpolation with Generative Priors from One-Step Diffusion](https://arxiv.org/abs/2611.33016v1)**  
  Authors: Dayeon Kim, Jeonghyeok Do, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33016v1.pdf)  
  Keywords: benchmark, diffusion model, film, frame interpolation, keyframe, video diffusion, video frame interpolation  
- **[OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution](https://arxiv.org/abs/2611.32473v1)**  
  Authors: Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32473v1.pdf)  
  Keywords: action-conditioned, autonomous driving, benchmark, camera control, diffusion model, driving, image to video, image-to-video, robotics, video diffusion, video generation  
- **[Get the Next Moment Right: Short-Term Event Planning for Physically Plausible Video Generation](https://arxiv.org/abs/2611.32337v1)**  
  Authors: Hao Liu, Xiang Tang, Ruotong Li, Xiaopeng Fan, Yujiu Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32337v1.pdf)  
  Keywords: physical, physical plausibility, physics, trajectory, video generation  
- **[Loupe: Reinforcing Knowledge-Intensive Video Generation Agents](https://arxiv.org/abs/2611.31895v1)**  
  Authors: Kai Zeng, Ruichuan An, Zhen Fang, Xi Fang, Han Lyu, Moran Li, Yingchen Yu, Yifan Dai, Bohan Zeng, Quanqing Xu, Zhengzhou Zhu, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31895v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zengkaiya.github.io/Loupe)  
  Keywords: evaluation, trajectory, video generation  
- **[GeoMVGen: Joint Appearance-Geometry Modeling for Multi-View Video Generation in Robotic Manipulation](https://arxiv.org/abs/2611.31689v1)**  
  Authors: Qiaoqiao Jia, Guile Wu, Dongfeng Bai  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31689v1.pdf)  
  Keywords: controllable, diffusion transformer, multi-view video, multi-view video generation, video diffusion, video diffusion transformer, video generation  
- **[Lyris: Layout-Guided Long Video Generation with Persistent 3D Memory](https://arxiv.org/abs/2611.31239v2)**  
  Authors: Chen Wang, Jiahui Huang, Riccardo de Lutio, Alex Trevithick, Bryan Chu, Jiawei Ren, Laura Leal-Taixé, Shengyu Huang, Lingjie Liu, Haithem Turki  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31239v2.pdf)  
  Keywords: layout, long video, minute-long, video generation  
- **[CineAct: Interaction-State Agents for Playable, Branching Film Generation](https://arxiv.org/abs/2611.30613v1)**  
  Authors: Junyan Lin, Jianqi Ma, Shujie Duan, Hanxin Zhu, Zhihao Hu, Jinming Liu, Shuai Li, Jun Zhang, Xin Jin, Chang Wen Chen, Weidong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30613v1.pdf)  
  Keywords: benchmark, film, film generation, interactive, layout, video generation  
- **[ColonoWorld: Camera-Controlled Full-Procedure Colonoscopy Video Generation](https://arxiv.org/abs/2611.30372v1)**  
  Authors: Jihwan Hong, Sunghwan Steve Cho, Ping Shu Ho, Joo Seong Kim, Bokyung Kim, Nam-Joon Kim, Simon See, Ji Won Kim, Jaeyoung Do  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30372v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://aidaslab.github.io/ColonoWorld)  
  Keywords: camera control, camera trajectory, trajectory, video generation, world model  
- **[SceneCast: Learning Indoor Scene Synthesis from Curated Synthetic Videos with LLM Reward](https://arxiv.org/abs/2611.30345v1)**  
  Authors: Ziyang Zong, Canming Xia, Haoran Xu, Guang Tan  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30345v1.pdf)  
  Keywords: controllable, video generation  
- **[Draft Forcing: Target-guided Speculative Drafting and Learned Verifier for Autoregressive Video Generation](https://arxiv.org/abs/2611.30328v1)**  
  Authors: Chenkai Xu, Yuji Ren, Zihui Liu, Yijie Jin, Yuhao Shen, Xin Wang, Yajing Chen, Keyang Luo, Shengju Qian, Litong Gong, Tiezheng Ge, Zhijie Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30328v1.pdf)  
  Keywords: autoregressive, autoregressive video, dit, streaming, trajectory, video diffusion, video generation  

### Human & Character Animation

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
- **[MotionCore: A Latent Neural Simulator for Video Generation with Rigid-Body Dynamics](https://arxiv.org/abs/2611.08904v2)**  
  Authors: Zheng Wang, Zhengwei Gong, Yuanzhi Liang, Haibin Huang, Chi Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.08904v2.pdf)  
  Keywords: body motion, controllable, diffusion model, dynamics, identity, physical, physical consistency, trajectory, video diffusion, video generation  
- **[EgoGeneralist: Unifying Egocentric Action-Video Tasks through Video-Native Modeling](https://arxiv.org/abs/2611.08477v3)**  
  Authors: Yanlin Jin, Bowen Yang, Cheng Zhang, Yifan Yang, Zhe Li, Jianfei Cai, Kai Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.08477v3.pdf)  
  Keywords: action-conditioned, dynamics, human motion, video generation  
- **[EmoReward: Self-Evolving Reward Calibration for Emotional Video Generation RL](https://arxiv.org/abs/2611.06518v2)**  
  Authors: Mingzhe Zheng, Yue Wu, Jing Tan, Chang Zou, Dengyang Jiang, Zeyue Tian, Xuanhua He, Ryan Xu, Yunyang Ge, Sihui Ji, Yunlong Lin, Kaihang Pan, Hongru Yan, Sixiang Chen, Dianyi Wang, Julian Zhang, Weijie Kong, Changlin Li, Lanqing Guo, Zhao Zhong, Qifeng Chen, Harry Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.06518v2.pdf)  
  Keywords: body motion, evaluation, video generation  

### Image-to-Video Generation

*Showing the latest 50 out of 74 papers*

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
- **[SciWorldBench: Do Video World Models Really Understand Scientific Experiments?](https://arxiv.org/abs/2611.20899v1)**  
  Authors: Xue Yang, Haonan Cai, Xinyu Hang, Zhimeng Huang, Xuanyi Liu, Chuanmin Jia, Siwei Ma  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.20899v1.pdf)  
  Keywords: benchmark, evaluation, image to video, image-to-video, video generation  
- **[TelePhysica: Agentic Reconstruction of Physically Interactive Scenes](https://arxiv.org/abs/2611.18078v1)**  
  Authors: Ruiqi Shu, Xufeng Zhan, Yuanzhi Liang, Haibin Huang, Chi Zhang, Xuelong Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.18078v1.pdf)  
  Keywords: benchmark, image to video, image-to-video, interactive, physical, trajectory, video diffusion, video synthesis  
- **[Not All Layers Are Equal in Image-to-Video Transfer](https://arxiv.org/abs/2611.11147v1)**  
  Authors: Thinesh Thiyakesan Ponbagavathi, Constantin Seibold, Alina Roitberg  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.11147v1.pdf) | [![GitHub](https://img.shields.io/github/stars/th-nesh/STRAP?style=social)](https://github.com/th-nesh/STRAP)  
  Keywords: architecture, efficient, image to video, image-to-video  

### Long Video Generation

*Showing the latest 50 out of 239 papers*

- **[Residual Guidance for Real-Time Interactive Video Generation](https://arxiv.org/abs/2611.32820v1)**  
  Authors: NaHyeon Park, Kyeong-Hwan Moon, Youjin Jeon, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32820v1.pdf)  
  Keywords: denoising, interactive, streaming, video generation  
- **[The Old Scene Lives in the Cache: Diagnosing and Shedding Stale History in Streaming Video Generation](https://arxiv.org/abs/2611.32116v1)**  
  Authors: Hao Zhou, Ziyang Xu, Chenhan Jin, Hao Qin, Shengze Xu, Tieyong Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32116v1.pdf)  
  Keywords: denoising, streaming, streaming video generation, video generation  
- **[Cheap Memory Costs Future Compute: Co-Designing Persistent KV and GPU Execution for Efficient Streaming Video Diffusion](https://arxiv.org/abs/2611.31892v1)**  
  Authors: Jian Yang, Zhizhuo Kou, Qiyuan Zhu, Han Chen, Sirui Han, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31892v1.pdf)  
  Keywords: denoising, distillation, dit, efficient, streaming, video diffusion  
- **[Dreamcatcher: Remembering What Surprises a World Model in Video Streams](https://arxiv.org/abs/2611.31765v1)**  
  Authors: Jinxi He, Ce Zhang, Wenhe Liu, Jianshu Zhang, Katia P. Sycara, Yaqi Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31765v1.pdf)  
  Keywords: dynamics, long video, streaming, video world model, world model  
- **[Lyris: Layout-Guided Long Video Generation with Persistent 3D Memory](https://arxiv.org/abs/2611.31239v2)**  
  Authors: Chen Wang, Jiahui Huang, Riccardo de Lutio, Alex Trevithick, Bryan Chu, Jiawei Ren, Laura Leal-Taixé, Shengyu Huang, Lingjie Liu, Haithem Turki  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31239v2.pdf)  
  Keywords: layout, long video, minute-long, video generation  
- **[Analyzing and Improving FlowMap Distillation of Autoregressive Video Models](https://arxiv.org/abs/2611.31164v1)**  
  Authors: Yong-Hyun Park, Guande He, Joon Hyeok Kim, Hansheng Chen, Kaifan Yu, Chaoqi Luo, Xun Huang, Jiatao Gu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31164v1.pdf)  
  Keywords: autoregressive, autoregressive video, consistency distillation, denoising, distillation, video generation  
- **[Draft Forcing: Target-guided Speculative Drafting and Learned Verifier for Autoregressive Video Generation](https://arxiv.org/abs/2611.30328v1)**  
  Authors: Chenkai Xu, Yuji Ren, Zihui Liu, Yijie Jin, Yuhao Shen, Xin Wang, Yajing Chen, Keyang Luo, Shengju Qian, Litong Gong, Tiezheng Ge, Zhijie Deng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30328v1.pdf)  
  Keywords: autoregressive, autoregressive video, dit, streaming, trajectory, video diffusion, video generation  
- **[Mass Forcing: On-Policy Mass-Aware Distillation for Autoregressive Video Generation](https://arxiv.org/abs/2611.29618v1)**  
  Authors: Yiyu Li, Fei Wei, Yong Wang, Zaiquan Yang, Gerhard Petrus Hancke, Xiangxiang Chu, Rynson W. H. Lau  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29618v1.pdf)  
  Keywords: autoregressive, autoregressive video, distillation, dynamics, video generation, video synthesis  
- **[ArgsWorld: Unifying 3DGS Scene Reconstruction, Generation and Extrapolation with Autoregressive Diffusion Transformer](https://arxiv.org/abs/2611.28792v1)**  
  Authors: Weiming Chen, Shuaiyan Liu, Xinyu Shao, Zhewen Chen, Tian Guan, Yonghong He, Xitong Ling  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28792v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://m4a1tastegood.github.io/ArgsWorld)  
  Keywords: autoregressive, diffusion model, diffusion transformer, distillation, dynamics, robotics, simulation, video generation  
- **[Plan Big, Paint Small: Semantic-Aware Computation Allocation for Efficient Autoregressive Video Generation](https://arxiv.org/abs/2611.28402v1)**  
  Authors: Yixuan Luo, Yanjing Li  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28402v1.pdf)  
  Keywords: autoregressive, autoregressive video, denoising, efficient, minute-long, video diffusion, video generation  

### Personalization & Customization

*Showing the latest 50 out of 141 papers*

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
- **[MOZAIC: An Audio-Video Deepfake Benchmark for Telling What Is Fake](https://arxiv.org/abs/2611.31301v1)**  
  Authors: Shaina Raza, Mohamed Hafez, Ahmed Y. Radwan, Khalid Elgazzar, Kathryn Hume  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31301v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://vectorinstitute.github.io/mozaic)  
  Keywords: benchmark, identity, video diffusion  
- **[Learning How a Body Moves: Few-Shot Body Inference for Visual World Models of Animated Characters](https://arxiv.org/abs/2611.28842v1)**  
  Authors: Amarnath R  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28842v1.pdf)  
  Keywords: benchmark, dynamics, few-shot, visual world model, world model  
- **[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v1)**  
  Authors: Chendong Xiang, Chengwen Zhang, Ruowen Zhao, Zeyuan Wang, Shuhe Huang, Rongxu Cui, Min Zhao, Fan Bao, Hengkai Tan, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28732v1.pdf)  
  Keywords: identity, trajectory, video generation, video to video, video-to-video  
- **[RecallWorld: Episodic Memory for Persistent Embodied Video World Models](https://arxiv.org/abs/2611.28666v1)**  
  Authors: Sarosij Bose, Gitika Karumuri, Chenqi Li, Allen Tu, Srikumar Sastry, Mellon Zhang, Avinash Ravichandran, Alexander Schwing, Konstantinos Karydis, Amit K. Roy Chowdhury  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28666v1.pdf)  
  Keywords: embodied, identity, video world model, world model  
- **[Refrain: Learning Multi-Shot Consistency from Inconsistent References for A$^2$O Video Generation](https://arxiv.org/abs/2611.27806v1)**  
  Authors: Hongru Yan, Yue Wu, Jian-Wei Zhang, Liangbin Xie, Mingzhe Zheng, Shenghua Gao  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.27806v1.pdf)  
  Keywords: evaluation, style, video generation  
- **[One Prior, Two Dynamics: Repurposing Video Diffusion Transformers for Self-Supervised Latent Action Learning](https://arxiv.org/abs/2611.26617v1)**  
  Authors: Yuxin Jiang, Wenqiang Sun, Jiaqi Li, Yuchao Gu, Lvmin Zhang, Ivor Tsang, Mike Zheng Shou  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.26617v1.pdf)  
  Keywords: action-conditioned, dit, dynamics, few-shot, video diffusion, video dit  

### Physical Understanding

*Showing the latest 50 out of 277 papers*

- **[iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction](https://arxiv.org/abs/2611.33141v1)**  
  Authors: Vansh Kapoor, Max Sobol Mark, Sreyas Venkataraman, Max Simchowitz, Aviral Kumar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33141v1.pdf)  
  Keywords: denoising, dynamics, efficient, evaluation, flow matching, video generation  
- **[PhysMend: Verification-Guided Program Refinement for Physics-Aware Video Generation](https://arxiv.org/abs/2611.32821v1)**  
  Authors: Meilong Xu, Ziyi Zhao, Bhagyashree Puranik, Shayda Moezzi, Yixiao Zhang, Kushan Thakkar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32821v1.pdf)  
  Keywords: physical, physical plausibility, physics, physics-aware, simulation, video generation  
- **[Contact Geometry for Generative Models: An Unbalanced Optimal Transport Formulation](https://arxiv.org/abs/2611.32547v1)**  
  Authors: Andrea Testa, Søren Hauberg, Andras Gabor Kupcsik, Tamim Asfour, Leonel Rozo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32547v1.pdf)  
  Keywords: dynamics, medical, robotics, video generation  
- **[Get the Next Moment Right: Short-Term Event Planning for Physically Plausible Video Generation](https://arxiv.org/abs/2611.32337v1)**  
  Authors: Hao Liu, Xiang Tang, Ruotong Li, Xiaopeng Fan, Yujiu Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32337v1.pdf)  
  Keywords: physical, physical plausibility, physics, trajectory, video generation  
- **[SPAR: Self-Referenced World-Model Rewards for Physical Alignment in Video Generation](https://arxiv.org/abs/2611.31958v1)**  
  Authors: Junyi Zhang, Qichao Wang, Wenzhe Qian, Yuanchuan Wang, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31958v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gavin-jy.github.io/spar-page)  
  Keywords: dynamics, image to video, image-to-video, physical, physical plausibility, text to video, text-to-video, video generation, world model  
- **[Dreamcatcher: Remembering What Surprises a World Model in Video Streams](https://arxiv.org/abs/2611.31765v1)**  
  Authors: Jinxi He, Ce Zhang, Wenhe Liu, Jianshu Zhang, Katia P. Sycara, Yaqi Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31765v1.pdf)  
  Keywords: dynamics, long video, streaming, video world model, world model  
- **[World Models as Native Latent Action Models](https://arxiv.org/abs/2611.30898v1)**  
  Authors: Qinyue Li, Weijie Qiao, Qingyi Tao, Zerui Gong, Zhe Yang, Quanzhou Li, Taolin Zhang, Jinglin He, Zhonghua Wu, Chen Change Loy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30898v1.pdf)  
  Keywords: benchmark, diffusion transformer, dynamics, leaderboard, video diffusion, video diffusion transformer, world model  
- **[AxE: Benchmarking Agent-Environment Generalization of Video World Models via Grounded Events](https://arxiv.org/abs/2611.30120v1)**  
  Authors: Haiyu Xu, Yiyang Chen, Jiayi Zhou, Jiaming Ji, Juntao Dai, Yaodong Yang, Boyuan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30120v1.pdf)  
  Keywords: benchmark, embodied, evaluation, physical, physical plausibility, video generation, world model  
- **[Mass Forcing: On-Policy Mass-Aware Distillation for Autoregressive Video Generation](https://arxiv.org/abs/2611.29618v1)**  
  Authors: Yiyu Li, Fei Wei, Yong Wang, Zaiquan Yang, Gerhard Petrus Hancke, Xiangxiang Chu, Rynson W. H. Lau  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29618v1.pdf)  
  Keywords: autoregressive, autoregressive video, distillation, dynamics, video generation, video synthesis  
- **[OnCache: Learning Dynamic Caching Schedules for Efficient Diffusion Inference](https://arxiv.org/abs/2611.29480v1)**  
  Authors: Zhikang Xie, Xichen Ye, Yifan Wu, Yuxuan Liu, Qianlong Wang, Haoshen Yu, Peizhu Gong, Weizhong Zhang, Cheng Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29480v1.pdf)  
  Keywords: denoising, dynamics, efficient, t2v, trajectory, video generation  

### Surveys & Benchmarks

*Showing the latest 50 out of 319 papers*

- **[iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction](https://arxiv.org/abs/2611.33141v1)**  
  Authors: Vansh Kapoor, Max Sobol Mark, Sreyas Venkataraman, Max Simchowitz, Aviral Kumar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33141v1.pdf)  
  Keywords: denoising, dynamics, efficient, evaluation, flow matching, video generation  
- **[RePix-VFI: Re-rendering Observed Pixels for Video Frame Interpolation with Generative Priors from One-Step Diffusion](https://arxiv.org/abs/2611.33016v1)**  
  Authors: Dayeon Kim, Jeonghyeok Do, Munchurl Kim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.33016v1.pdf)  
  Keywords: benchmark, diffusion model, film, frame interpolation, keyframe, video diffusion, video frame interpolation  
- **[OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution](https://arxiv.org/abs/2611.32473v1)**  
  Authors: Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32473v1.pdf)  
  Keywords: action-conditioned, autonomous driving, benchmark, camera control, diffusion model, driving, image to video, image-to-video, robotics, video diffusion, video generation  
- **[EffectWAM: Learning Action-Grounded Effects for Robot Manipulation](https://arxiv.org/abs/2611.32053v1)**  
  Authors: Yuan Zhang, Hao Cui, Jingfei Ni, Meiyi Wang, Xin Nie, Chi Liu, Wenjie Xu, Lin Gao, Hao Li, Xianhe Zhang, Jiajia Wu, Diyuan Liu, Jia Pan, Chao Ji  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32053v1.pdf)  
  Keywords: embodied, evaluation, flow matching, video synthesis  
- **[Loupe: Reinforcing Knowledge-Intensive Video Generation Agents](https://arxiv.org/abs/2611.31895v1)**  
  Authors: Kai Zeng, Ruichuan An, Zhen Fang, Xi Fang, Han Lyu, Moran Li, Yingchen Yu, Yifan Dai, Bohan Zeng, Quanqing Xu, Zhengzhou Zhu, Wentao Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31895v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zengkaiya.github.io/Loupe)  
  Keywords: evaluation, trajectory, video generation  
- **[Diffutoon-2: Toon Shading with Video Diffusion Models](https://arxiv.org/abs/2611.30945v1)**  
  Authors: Yuze Sun, Zhongjie Duan, Yingda Chen, Jingjing Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30945v1.pdf)  
  Keywords: denoising, evaluation, human evaluation, style, video diffusion  
- **[World Models as Native Latent Action Models](https://arxiv.org/abs/2611.30898v1)**  
  Authors: Qinyue Li, Weijie Qiao, Qingyi Tao, Zerui Gong, Zhe Yang, Quanzhou Li, Taolin Zhang, Jinglin He, Zhonghua Wu, Chen Change Loy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30898v1.pdf)  
  Keywords: benchmark, diffusion transformer, dynamics, leaderboard, video diffusion, video diffusion transformer, world model  
- **[Optimising VLM Harnesses to Localise Errors in Generated Videos](https://arxiv.org/abs/2611.30673v2)**  
  Authors: Ankit Yadav, Nikhil Cherian Kurian, Arpit Garg, Lingqiao Liu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30673v2.pdf)  
  Keywords: benchmark, evaluation, video generation  
- **[CineAct: Interaction-State Agents for Playable, Branching Film Generation](https://arxiv.org/abs/2611.30613v1)**  
  Authors: Junyan Lin, Jianqi Ma, Shujie Duan, Hanxin Zhu, Zhihao Hu, Jinming Liu, Shuai Li, Jun Zhang, Xin Jin, Chang Wen Chen, Weidong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30613v1.pdf)  
  Keywords: benchmark, film, film generation, interactive, layout, video generation  
- **[AxE: Benchmarking Agent-Environment Generalization of Video World Models via Grounded Events](https://arxiv.org/abs/2611.30120v1)**  
  Authors: Haiyu Xu, Yiyang Chen, Jiayi Zhou, Jiaming Ji, Juntao Dai, Yaodong Yang, Boyuan Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30120v1.pdf)  
  Keywords: benchmark, embodied, evaluation, physical, physical plausibility, video generation, world model  

### Text-to-Video Generation

*Showing the latest 50 out of 120 papers*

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
- **[When a Larger Guidance Scale Repairs Text-to-Video Failures and When It Does Not](https://arxiv.org/abs/2611.23025v1)**  
  Authors: Taewon Kang, Matthias Zwicker  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.23025v1.pdf)  
  Keywords: denoising, diffusion model, text to video, text-to-video, video diffusion  
- **[VidRouteBench: A Benchmark for Budgeted Video-Generation Routing](https://arxiv.org/abs/2611.28099v1)**  
  Authors: Dayu Wang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28099v1.pdf)  
  Keywords: benchmark, style, text to video, text-to-video, video generation  
- **[Causal Dioramas: Controllable Video Generation, Revision and Editing via Intervention](https://arxiv.org/abs/2611.28098v1)**  
  Authors: Yifan Shen, Xinyi Yang, Peiyuan Zhu, Yichang Jian, Jinyuan Hu, Xilin He, Fengming Zhu, Guangyi Chen, Kun Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28098v1.pdf)  
  Keywords: cinematic, concept, controllable, t2v, video generation  

### Video Editing

*Showing the latest 50 out of 86 papers*

- **[PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics](https://arxiv.org/abs/2611.29184v1)**  
  Authors: Conghan Yue, Yuanjie Chen, Yunyan Xiao, Zeyu Peng, Xingsong Ye, Ya Gao, Yanglin Huang, WeiYao Zhang, Yue Han, Zhineng Chen, Yu-Gang Jiang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29184v1.pdf)  
  Keywords: benchmark, dynamics, physical, video editing  
- **[Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts](https://arxiv.org/abs/2611.28732v1)**  
  Authors: Chendong Xiang, Chengwen Zhang, Ruowen Zhao, Zeyuan Wang, Shuhe Huang, Rongxu Cui, Min Zhao, Fan Bao, Hengkai Tan, Jun Zhu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.28732v1.pdf)  
  Keywords: identity, trajectory, video generation, video to video, video-to-video  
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
- **[DeltaHarness: Self-Evolving Harnesses for Resource-Adaptive Tool Execution](https://arxiv.org/abs/2611.21688v1)**  
  Authors: Lecheng Yan, Jianze Lin, Xicheng Han, Xiantao Xu, Wenxi Li, Chenyang Lyu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.21688v1.pdf)  
  Keywords: physical, video editing  

### Video Inpainting & Completion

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
- **[TrackTok: Semantically Persistent Tokens for Latent Video Generation](https://arxiv.org/abs/2610.33857v4)**  
  Authors: Nhi Pham, Christopher Wewer, Bernt Schiele, Jonas Fischer, Jan Eric Lenssen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.33857v4.pdf) | [![GitHub](https://img.shields.io/github/stars/phamleyennhi/tracktok?style=social)](https://github.com/phamleyennhi/tracktok)  
  Keywords: efficient, frame prediction, latent video, video generation  
- **[Learning to Correct Geometry in Generated Videos](https://arxiv.org/abs/2610.23856v1)**  
  Authors: Weijie Lyu, Tiancheng Shen, Jason Li, Yujing Wang, Xiaoyuan Wang, Haobo Yuan, Yizhou Zhao, Ming-Hsuan Yang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.23856v1.pdf)  
  Keywords: camera motion, image to video, image-to-video, trajectory, video inpainting, video to video, video-to-video  
- **[Perceive, Predict, and Plan: a Unified World Action Model for Egocentric Dexterous Manipulation](https://arxiv.org/abs/2610.22363v2)**  
  Authors: Zirui Wu, Chen Guo, Tianjian Jiang, Zeren Jiang, Zeming Li, Lingchen Yang, Longteng Duan, Ying Xue, Handi Yin, Shenyuan Gao, Martin R. Oswald, Jun Zhang, Ping Tan, Jie Song  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2610.22363v2.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://p3-wam.pages.dev)  
  Keywords: action-conditioned, architecture, diffusion transformer, evaluation, video diffusion, video diffusion transformer, video generation, video prediction  

### Video Super-Resolution & Enhancement

*Showing the latest 50 out of 180 papers*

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
- **[The Old Scene Lives in the Cache: Diagnosing and Shedding Stale History in Streaming Video Generation](https://arxiv.org/abs/2611.32116v1)**  
  Authors: Hao Zhou, Ziyang Xu, Chenhan Jin, Hao Qin, Shengze Xu, Tieyong Zeng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32116v1.pdf)  
  Keywords: denoising, streaming, streaming video generation, video generation  
- **[Cheap Memory Costs Future Compute: Co-Designing Persistent KV and GPU Execution for Efficient Streaming Video Diffusion](https://arxiv.org/abs/2611.31892v1)**  
  Authors: Jian Yang, Zhizhuo Kou, Qiyuan Zhu, Han Chen, Sirui Han, Yike Guo  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31892v1.pdf)  
  Keywords: denoising, distillation, dit, efficient, streaming, video diffusion  
- **[On-Policy Codec Distillation for Efficient All-in-One Video Generation](https://arxiv.org/abs/2611.31184v1)**  
  Authors: Boyang Wang, Kevin Blackburn-Matzen, Oindrila Saha, Matheus Gadelha, Zezhou Cheng  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31184v1.pdf)  
  Keywords: denoising, diffusion model, distillation, dit, efficient, identity, video diffusion, video generation  
- **[Analyzing and Improving FlowMap Distillation of Autoregressive Video Models](https://arxiv.org/abs/2611.31164v1)**  
  Authors: Yong-Hyun Park, Guande He, Joon Hyeok Kim, Hansheng Chen, Kaifan Yu, Chaoqi Luo, Xun Huang, Jiatao Gu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31164v1.pdf)  
  Keywords: autoregressive, autoregressive video, consistency distillation, denoising, distillation, video generation  
- **[Diffutoon-2: Toon Shading with Video Diffusion Models](https://arxiv.org/abs/2611.30945v1)**  
  Authors: Yuze Sun, Zhongjie Duan, Yingda Chen, Jingjing Chen  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30945v1.pdf)  
  Keywords: denoising, evaluation, human evaluation, style, video diffusion  
- **[OnCache: Learning Dynamic Caching Schedules for Efficient Diffusion Inference](https://arxiv.org/abs/2611.29480v1)**  
  Authors: Zhikang Xie, Xichen Ye, Yifan Wu, Yuxuan Liu, Qianlong Wang, Haoshen Yu, Peizhu Gong, Weizhong Zhang, Cheng Jin  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.29480v1.pdf)  
  Keywords: denoising, dynamics, efficient, t2v, trajectory, video generation  

### World Models & Simulation

*Showing the latest 50 out of 244 papers*

- **[PhysMend: Verification-Guided Program Refinement for Physics-Aware Video Generation](https://arxiv.org/abs/2611.32821v1)**  
  Authors: Meilong Xu, Ziyi Zhao, Bhagyashree Puranik, Shayda Moezzi, Yixiao Zhang, Kushan Thakkar  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32821v1.pdf)  
  Keywords: physical, physical plausibility, physics, physics-aware, simulation, video generation  
- **[Residual Guidance for Real-Time Interactive Video Generation](https://arxiv.org/abs/2611.32820v1)**  
  Authors: NaHyeon Park, Kyeong-Hwan Moon, Youjin Jeon, Hyunjung Shim  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32820v1.pdf)  
  Keywords: denoising, interactive, streaming, video generation  
- **[Sol$^{3}$: Accelerating Video Diffusion for Free via Hierarchical Sparse Attention Routing](https://arxiv.org/abs/2611.32562v1)**  
  Authors: Guoxin Fan, Weilun Feng, Chuanguang Yang, Mingqiang Wu, Xiaokun Liu, Jitao Lu, Zhulin An, Libo Huang, Boyu Diao, Di Gao, Yongjun Xu  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32562v1.pdf) | [![GitHub](https://img.shields.io/github/stars/FofGofx/sol3?style=social)](https://github.com/FofGofx/sol3)  
  Keywords: simulation, sparse attention, video diffusion, video generation, world simulation  
- **[OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution](https://arxiv.org/abs/2611.32473v1)**  
  Authors: Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32473v1.pdf)  
  Keywords: action-conditioned, autonomous driving, benchmark, camera control, diffusion model, driving, image to video, image-to-video, robotics, video diffusion, video generation  
- **[SurgGenesis: A Generative Surgical World Model for Future-Aware Surgical Understanding](https://arxiv.org/abs/2611.32054v1)**  
  Authors: Qirui Zhong, Quande Liu, Yang Chen, Cheng Xue  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.32054v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://zh-qr.github.io/SurgGenesis)  
  Keywords: diffusion model, video diffusion, world model  
- **[SPAR: Self-Referenced World-Model Rewards for Physical Alignment in Video Generation](https://arxiv.org/abs/2611.31958v1)**  
  Authors: Junyi Zhang, Qichao Wang, Wenzhe Qian, Yuanchuan Wang, Min Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31958v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://gavin-jy.github.io/spar-page)  
  Keywords: dynamics, image to video, image-to-video, physical, physical plausibility, text to video, text-to-video, video generation, world model  
- **[Dreamcatcher: Remembering What Surprises a World Model in Video Streams](https://arxiv.org/abs/2611.31765v1)**  
  Authors: Jinxi He, Ce Zhang, Wenhe Liu, Jianshu Zhang, Katia P. Sycara, Yaqi Xie  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.31765v1.pdf)  
  Keywords: dynamics, long video, streaming, video world model, world model  
- **[World Models as Native Latent Action Models](https://arxiv.org/abs/2611.30898v1)**  
  Authors: Qinyue Li, Weijie Qiao, Qingyi Tao, Zerui Gong, Zhe Yang, Quanzhou Li, Taolin Zhang, Jinglin He, Zhonghua Wu, Chen Change Loy  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30898v1.pdf)  
  Keywords: benchmark, diffusion transformer, dynamics, leaderboard, video diffusion, video diffusion transformer, world model  
- **[CineAct: Interaction-State Agents for Playable, Branching Film Generation](https://arxiv.org/abs/2611.30613v1)**  
  Authors: Junyan Lin, Jianqi Ma, Shujie Duan, Hanxin Zhu, Zhihao Hu, Jinming Liu, Shuai Li, Jun Zhang, Xin Jin, Chang Wen Chen, Weidong Zhang  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30613v1.pdf)  
  Keywords: benchmark, film, film generation, interactive, layout, video generation  
- **[ColonoWorld: Camera-Controlled Full-Procedure Colonoscopy Video Generation](https://arxiv.org/abs/2611.30372v1)**  
  Authors: Jihwan Hong, Sunghwan Steve Cho, Ping Shu Ho, Joo Seong Kim, Bokyung Kim, Nam-Joon Kim, Simon See, Ji Won Kim, Jaeyoung Do  
  Links: [![PDF](https://img.shields.io/badge/PDF-arXiv-b31b1b.svg)](https://arxiv.org/pdf/2611.30372v1.pdf) | [![Project](https://img.shields.io/badge/-Project-blue)](https://aidaslab.github.io/ColonoWorld)  
  Keywords: camera control, camera trajectory, trajectory, video generation, world model  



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
