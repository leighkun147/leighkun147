<div align="center">

[![Header](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=23&duration=2800&pause=1000&color=10B981&center=true&vCenter=true&multiline=true&repeat=false&width=820&height=75&lines=Leykun+Hailemichael+Hagos+%2F%2F+leighkun147;Kernel+Networking+(eBPF%2FXDP)+%E2%80%A2+Cloud+Infrastructure+%E2%80%A2+Distributed+Systems)](https://github.com/leighkun147)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=06B6D4)](https://www.linkedin.com/in/leykunhhagos/)
[![Email](https://img.shields.io/badge/leighkun147%40gmail.com-0D1117?style=for-the-badge&logo=gmail&logoColor=10B981)](mailto:leighkun147@gmail.com)
[![Website](https://img.shields.io/badge/mehaltech.com-0D1117?style=for-the-badge&logo=google-chrome&logoColor=06B6D4)](https://mehaltech.com)

</div>

---

### `0x01 // SYSTEM PROFILE`

```yaml
engineer:
  name: Leykun Hailemichael Hagos
  handle: leighkun147
  focus: Cloud Infrastructure • Linux Kernel Networking (eBPF/XDP/TC) • Distributed & Autonomous Systems
  roles:
    - "Software Engineering @ Samsun University"
    - "Principal Researcher @ TÜBİTAK 2209-A (Zero-Trust eBPF Kubernetes Networking)"
    - "Co-Founder @ Vector AI Laboratories PLC"
    - "Founder & Instructor @ SYS Academy (Python Backend, Cloud APIs & Systems)"
  philosophy: "Build from first principles—NIC-layer packet hooks, cgroups isolation, deterministic execution engines, and bare-metal distributed pipelines."

active_research_and_engineering:
  kernel_and_networking: "eBPF (XDP/TC) dynamic zero-trust ingress/egress control in C & Go for multi-node Kubernetes clusters (TÜBİTAK 2209-A)"
  cloud_and_sandboxing: "Hardened untrusted code execution runtimes using Docker, Linux cgroups, namespaces, and Microsoft Azure"
  autonomous_robotics: "TEKNOFEST 2026 Autonomous RoboTaxi navigation stack (ROS 2 Jazzy, Nav2 MPPI, SmacPlannerHybrid, Behavior Trees, Gazebo Harmonic)"
  edge_and_ai_infra: "Serverless Cloudflare Workers/D1 edge platforms (VectorLab) and large-scale LLM dataset synthesis pipelines (ScaleGen300k)"
```

---

### `0x02 // KERNEL, CLOUD & NETWORKING SYSTEMS`

| System | Architecture & Technical Scope | Core Stack |
| :--- | :--- | :--- |
| [**`XDP_packet_inspector_in_c`**](https://github.com/leighkun147/XDP_packet_inspector_in_c) | Kernel-level packet inspection written in C using **eBPF/XDP** to parse and filter network frames directly at the NIC driver layer before `sk_buff` allocation. | `C` • `eBPF` • `XDP` • `Linux Kernel` |
| **`TÜBİTAK 2209-A Zero-Trust eBPF`** *(Active R&D)* | Dynamic zero-trust network access control prototype combining **eBPF TC & XDP hooks** in C and Go for multi-node **Kubernetes** container environments. | `C` • `Go` • `eBPF (XDP/TC)` • `Kubernetes` |
| [**`CloudExecBox`**](https://github.com/leighkun147/CloudExecBox) | Cloud-native remote code execution and deterministic grading platform deployed on **Microsoft Azure**—runs untrusted multi-language code in isolated Docker sandboxes with `cgroups` limits, Node.js execution workers, and SQLite (`grader.db`). | `Node.js` • `Docker` • `cgroups` • `Azure` • `SQLite` |
| [**`vectorlab-TMA`**](https://github.com/leighkun147/vectorlab-TMA) | Low-latency serverless edge assessment platform and Telegram Mini App built for high-concurrency national exam prep and live Olympiad competitions. | `JavaScript` • `Cloudflare Workers` • `D1` • `KV` |

---

### `0x03 // AUTONOMOUS ROBOTICS, AI INFRA & PRODUCTION APPS`

| System | Architecture & Technical Scope | Core Stack |
| :--- | :--- | :--- |
| [**`EVOART-O`**](https://github.com/leighkun147/EVOART-O) | **TEKNOFEST 2026** Autonomous RoboTaxi stack (Work Package 7 / İP-7) featuring Ackermann-steered navigation, `Nav2` MPPI controller, `SmacPlannerHybrid`, Behavior Trees, GeoJSON waypoint parsing, and YOLOv8 perception. | `C++` • `Python` • `ROS 2 Jazzy` • `Nav2` • `Gazebo` |
| [**`scalegen300k-generator-pipeline`**](https://github.com/leighkun147/scalegen300k-generator-pipeline) | High-throughput automated textbook-to-Markdown extraction and LLM question synthesis pipeline engineered across distributed GPU and VPS compute nodes. | `Python` • `MinerU` • `DeepSeek` • `Distributed Compute` |
| [**`CodeMarix`**](https://github.com/leighkun147/CodeMarix) | Open-source multi-LLM code generation benchmarking harness evaluating models across languages using an $M^2$ peer-review scoring matrix. | `Python` • `Streamlit` • `Firebase` |
| [**`agent-loop-framework`**](https://github.com/leighkun147/agent-loop-framework) | Lightweight, first-principles autonomous agent execution loop built from scratch without heavy orchestration abstractions. | `Python` • `Tool-Calling` • `LLM Runtime` |
| [**`vectorlab_cientside_flutter_app`**](https://github.com/leighkun147/vectorlab_cientside_flutter_app) & [**`MatricMate`**](https://github.com/leighkun147/MatricMate) | Offline-first Flutter mobile platforms for EUEE exam preparation, featuring local sync engines, analytics, and production Google Play deployment. | `Dart` • `Flutter` • `Firebase` • `SQLite` |

---

### `0x04 // ENGINEERING STACK`

**Kernel, Networking & Cloud Infrastructure**

![Linux](https://img.shields.io/badge/Linux_%2F_cgroups_%2F_Namespaces-0D1117?style=for-the-badge&logo=linux&logoColor=10B981)
![eBPF](https://img.shields.io/badge/eBPF_%2F_XDP_%2F_TC-0D1117?style=for-the-badge&logo=linux&logoColor=06B6D4)
![Kubernetes](https://img.shields.io/badge/Kubernetes-0D1117?style=for-the-badge&logo=kubernetes&logoColor=06B6D4)
![Docker](https://img.shields.io/badge/Docker-0D1117?style=for-the-badge&logo=docker&logoColor=06B6D4)
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0D1117?style=for-the-badge&logo=microsoftazure&logoColor=06B6D4)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers_%2F_D1_%2F_R2-0D1117?style=for-the-badge&logo=cloudflare&logoColor=10B981)

**Systems & Application Languages**

![C](https://img.shields.io/badge/C-0D1117?style=for-the-badge&logo=c&logoColor=06B6D4)
![C++](https://img.shields.io/badge/C++-0D1117?style=for-the-badge&logo=cplusplus&logoColor=06B6D4)
![Go](https://img.shields.io/badge/Go-0D1117?style=for-the-badge&logo=go&logoColor=06B6D4)
![Python](https://img.shields.io/badge/Python-0D1117?style=for-the-badge&logo=python&logoColor=10B981)
![C#](https://img.shields.io/badge/C%23_%2F_.NET-0D1117?style=for-the-badge&logo=csharp&logoColor=06B6D4)
![Node.js](https://img.shields.io/badge/Node.js_%2F_JS-0D1117?style=for-the-badge&logo=nodedotjs&logoColor=10B981)
![Dart](https://img.shields.io/badge/Dart_%2F_Flutter-0D1117?style=for-the-badge&logo=dart&logoColor=06B6D4)

**Robotics, AI & Storage**

![ROS 2](https://img.shields.io/badge/ROS_2_Jazzy_%2F_Nav2-0D1117?style=for-the-badge&logo=ros&logoColor=10B981)
![OpenCV](https://img.shields.io/badge/OpenCV_%2F_YOLOv8-0D1117?style=for-the-badge&logo=opencv&logoColor=06B6D4)
![LangChain](https://img.shields.io/badge/LangChain_%2F_LLM_Agents-0D1117?style=for-the-badge&logo=langchain&logoColor=10B981)
![SQLite](https://img.shields.io/badge/SQLite-0D1117?style=for-the-badge&logo=sqlite&logoColor=06B6D4)
![Firebase](https://img.shields.io/badge/Firebase-0D1117?style=for-the-badge&logo=firebase&logoColor=10B981)

---

### `0x05 // GITHUB TELEMETRY`

<p align="center">
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=leighkun147&show_icons=true&include_all_commits=true&count_private=true&bg_color=0D1117&border_color=1E293B&title_color=10B981&icon_color=06B6D4&text_color=CBD5E1&ring_color=10B981" alt="GitHub Stats" />
  <img height="165" src="https://streak-stats.demolab.com?user=leighkun147&background=0D1117&border=1E293B&stroke=1E293B&ring=10B981&fire=06B6D4&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=10B981&sideLabels=94A3B8&dates=64748B" alt="GitHub Streak" />
</p>

<p align="center">
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=leighkun147&layout=compact&langs_count=8&bg_color=0D1117&border_color=1E293B&title_color=10B981&text_color=CBD5E1" alt="Top Languages" />
</p>