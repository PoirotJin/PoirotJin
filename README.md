<div align="center">

# Fangcheng Jin

**Ph.D. Student @ Institute of Automation, Chinese Academy of Sciences (CASIA / UCAS)**  
*Beijing Key Laboratory of Industrial Embodied Intelligence · Advised by Prof. Guodong Yang*  
*Research Intern @ 中科慧灵 (2024.03 – Present)*

[![Homepage](https://img.shields.io/badge/Homepage-poirotjin.github.io-0f2942?style=flat-square)](https://poirotjin.github.io)
[![arXiv](https://img.shields.io/badge/arXiv-Papers-b31b1b?style=flat-square)](https://arxiv.org/search/cs?searchtype=author&query=Jin%2C+Fangcheng)
[![Email](https://img.shields.io/badge/Email-jinfangcheng2023%40ia.ac.cn-334155?style=flat-square)](mailto:jinfangcheng2023@ia.ac.cn)

</div>

---

### Research Focus

I build **physical simulation infrastructure, motion generation & retargeting pipelines, and real-robot evaluation/adaptation systems** for humanoid and embodied robots:

- **Heterogeneous GPU Simulation** — Topology-aware compilation and adaptive contact-pool management on `MuJoCo Warp`
- **Real-Robot Evaluation & Adaptation** — Onboard IMU/encoder dynamics identification, online delay compensation, and paired hardware testing (`Unitree G1`, `CASBOT 02`)
- **Motion Generation, Retargeting & Physics-Gated Agents** — Typed motion programs, GPU-vectorized primal-dual spectral retargeting, and auditable dynamics-gated validation workflows
- **Whole-Body Control & Distillation** — Decoupled privileged policy distillation and representation supervision for humanoid locomotion and tracking

---

### Selected Works & Open-Source Systems

| Project | Focus | Status | Links |
| :--- | :--- | :--- | :--- |
| **Lagrange** | Heterogeneous GPU-parallel robot simulation & adaptive contact-pool isolation on `MuJoCo Warp` (1.7× throughput & −79% peak VRAM vs. unified padding; 1.8× faster end-to-end vs. serial multi-instance) | First Author · arXiv 2026 | [arXiv](https://arxiv.org/abs/2612.33284) · [Code](https://github.com/PoirotJin/Lagrange) |
| **ShadowMimic** | Frozen proprioceptive dynamics predictor for online delay compensation, blind actuator identification from onboard logs, and Unitree G1 adaptation | First Author · IEEE RA-L Under Review | [arXiv](https://arxiv.org/abs/2612.29589) · [Code](https://github.com/PoirotJin/ShadowMimic) |
| **Kinora** | Auditable motion generation, splicing & local text-editing agent with MuJoCo dynamics-gated validation and video-to-skill library pipeline | Solo Author · arXiv 2026 | [arXiv](https://arxiv.org/abs/2611.11601) · [Code](https://github.com/PoirotJin/kinora) |
| **Teacher Motion Priors** | Decoupled privileged policy distillation with adversarial motion priors for humanoid locomotion over challenging terrain | First Author · **IROS 2025** | [arXiv](https://arxiv.org/abs/2504.10390) |
| **MAGE** | Single-stage privileged representation supervision for whole-body humanoid motion tracking (96.10% on 1,000 AMASS motions; 18/20 zero-shot on 21-DoF hardware) | First Author · ICRA Under Review | [Teaser & Demo](https://github.com/PoirotJin/MAGE) |
| **EIDO** | GPU-vectorized primal-dual spectral L2O (`EidoNet`) + 3-step safety certifier for cross-morphology humanoid retargeting (43.6 ms/clip GPU) | Solo Author · In Prep | [Teaser & Results](https://github.com/PoirotJin/Eido-Project) |
| **Kora** | Typed motion programs, <0.1 ms STN static compiler, 450M ST-DiT flow matching, and Sobolev $H^2$ local contact editing with independent rollback | Solo Author · In Prep | [Teaser & Showcase](https://github.com/PoirotJin/Kora) |

---

### Tech Stack

`Python` · `C++` · `PyTorch` · `MuJoCo / MuJoCo Warp` · `Reinforcement Learning` · `Flow Matching` · `System Identification` · `Unitree G1` · `CASBOT 02` · `CLI / MCP Tooling`
