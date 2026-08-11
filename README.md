# Microservices Monitoring & Load Testing Framework 🌩️📈

[![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes%20%7C%20K3s-blue.svg)](https://kubernetes.io/)
[![Observability](https://img.shields.io/badge/Observability-Prometheus%20%7C%20Grafana-orange.svg)](https://prometheus.io/)
[![Load Testing](https://img.shields.io/badge/Testing-Locust-green.svg)](https://locust.io/)
[![Cloud](https://img.shields.io/badge/Topology-Public%20%7C%20Private%20%7C%20Multi--Cloud%20%7C%20Edge-purple.svg)]()

## 📌 Overview
This repository hosts a high-fidelity benchmarking and monitoring framework for hosting, observing, and stress-testing microservices applications across heterogeneous cloud topologies. Using the **Google Online Boutique** (11-tier microservice architecture), this project evaluates system behavior, throughput, CPU/Memory saturation, network latency, and resilience across **Public Cloud (Azure)**, **Private Cloud (IITD Baadal)**, **Multi-Cloud (Azure + GCP Mesh)**, and **Edge Computing (K3s)**.

---

## 🗂️ Project Repository Map

```
MicroService-Monitoring-System/
├── README.md                                    # Master project documentation & index
├── docs/                                        # Documentation, presentations, and guides
│   ├── presentations/                           # Project slide decks (PDF & PPTX)
│   ├── setup/                                   # Topology setup and deployment guides
│   └── references/                              # Benchmark reference literature
└── results/                                     # Benchmark datasets, reports & metrics
    ├── private-cloud/                           # IITD Baadal Cloud benchmarks
    ├── public-cloud/                            # Azure Single-Node & Multi-Node benchmarks
    └── multi-cloud/                             # Azure + GCP Tailscale mesh benchmarks
```

---

## 📚 Documentation & Presentations

| Category | File | Description |
| :--- | :--- | :--- |
| **Presentation Deck** | 📊 [Cornerstone Project Presentation (PDF)](docs/presentations/Cornerstone_Project_Presentation.pdf) <br> 📑 [Cornerstone Project Presentation (PPTX)](docs/presentations/Cornerstone_Project_Presentation.pptx) | Initial project proposal and system design slides |
| **Final Presentation** | 📊 [Cornerstone Final Presentation (PDF)](docs/presentations/Cornerstone_Final_Presentation.pdf) <br> 📑 [Cornerstone Final Presentation (PPTX)](docs/presentations/Cornerstone_Final_Presentation.pptx) | Complete experimental findings and performance analysis |
| **Setup & Guides** | 🛠️ [Cloud Topology Setups Guide (PDF)](docs/setup/Setups.pdf) | Configuration steps for Azure, Baadal Cloud, and Prometheus/Grafana |
| **Edge Topology** | ⚡ [Edge Deployment Guide (PDF)](docs/setup/Edge_Deployment.pdf) | K3s nodeSelector topology for high-availability frontend microservices |
| **Reference Literature** | 📖 [HydraGen Benchmark Generator (PDF)](docs/references/HydraGen_Microservice_Benchmark_Generator.pdf) | Reference paper on microservice benchmark generation |

---

## 📊 Summary of Experimental Benchmarks (at 200 Users)

| Cloud Topology | Avg Latency (ms) | Throughput (RPS) | CPU Saturation | Memory Saturation | Key Insight |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Azure Public Cloud (Multi-Node)** | **148 ms** | **61.65** | 14.7% | 43.1% | Linear horizontal scaling; 76% latency reduction over single node |
| **IITD Baadal (Private Cloud)** | **3,530 ms** | **29.57** | 69.5% | 90.8% | Hardware saturation under high concurrent user load |
| **Multi-Cloud (Azure + GCP Mesh)** | **3,633 ms** | **34.10** | 45.5% | 69.9% | Tailscale VPN encryption overhead adds ~10x latency penalty |

---

## 📁 Experimental Findings & Benchmark Catalog

### 1. 🏢 Private Cloud Benchmarks (IITD Baadal Cloud)
* 📄 **Topology Report:** [Private Cloud Overview Report (PDF)](results/private-cloud/PrivateCloud_Overview.pdf)

| Load Tier | Locust Report | Telemetry Datasets (CSV) | Metric Screenshots |
| :--- | :--- | :--- | :--- |
| **Low Load** *(10 Users)* | 📄 [Report PDF](results/private-cloud/low-load/PrivateLowLoad.pdf) <br> 🌐 [Interactive HTML](results/private-cloud/low-load/PrivateLowLoad.html) | 📊 [Requests CSV](results/private-cloud/low-load/Locust_2026-04-20-15h14_locustfile.py_http___frontend_80_requests.csv) <br> ❌ [Failures CSV](results/private-cloud/low-load/Locust_2026-04-20-15h14_locustfile.py_http___frontend_80_failures.csv) <br> ⚠️ [Exceptions CSV](results/private-cloud/low-load/Locust_2026-04-20-15h14_locustfile.py_http___frontend_80_exceptions.csv) | 🖼️ [Dashboard 1](results/private-cloud/low-load/Screenshot%202026-04-20%20at%208.49.57%E2%80%AFPM.png) • [Dashboard 2](results/private-cloud/low-load/Screenshot%202026-04-20%20at%208.56.15%E2%80%AFPM.png) • [Dashboard 3](results/private-cloud/low-load/Screenshot%202026-04-20%20at%208.56.48%E2%80%AFPM.png) • [Dashboard 4](results/private-cloud/low-load/Screenshot%202026-04-20%20at%208.57.07%E2%80%AFPM.png) • [Dashboard 5](results/private-cloud/low-load/Screenshot%202026-04-20%20at%208.58.11%E2%80%AFPM.png) • [Dashboard 6](results/private-cloud/low-load/Screenshot%202026-04-20%20at%208.58.50%E2%80%AFPM.png) |
| **Medium Load** *(50 Users)* | 📄 [Report PDF](results/private-cloud/medium-load/PrivateMedLoad.pdf) <br> 🌐 [Interactive HTML](results/private-cloud/medium-load/PrivateMedLoad.html) | 📊 [Requests CSV](results/private-cloud/medium-load/Locust_2026-04-20-15h32_locustfile.py_http___frontend_80_requests.csv) <br> ❌ [Failures CSV](results/private-cloud/medium-load/Locust_2026-04-20-15h32_locustfile.py_http___frontend_80_failures.csv) <br> ⚠️ [Exceptions CSV](results/private-cloud/medium-load/Locust_2026-04-20-15h32_locustfile.py_http___frontend_80_exceptions.csv) | 🖼️ [Dashboard 1](results/private-cloud/medium-load/Screenshot%202026-04-20%20at%209.07.43%E2%80%AFPM.png) • [Dashboard 2](results/private-cloud/medium-load/Screenshot%202026-04-20%20at%209.09.10%E2%80%AFPM.png) • [Dashboard 3](results/private-cloud/medium-load/Screenshot%202026-04-20%20at%209.13.32%E2%80%AFPM.png) • [Dashboard 4](results/private-cloud/medium-load/Screenshot%202026-04-20%20at%209.14.52%E2%80%AFPM.png) • [Dashboard 5](results/private-cloud/medium-load/Screenshot%202026-04-20%20at%209.15.50%E2%80%AFPM.png) • [Dashboard 6](results/private-cloud/medium-load/Screenshot%202026-04-20%20at%209.16.38%E2%80%AFPM.png) |
| **High Load** *(200 Users)* | 📄 [Report PDF](results/private-cloud/high-load/PrivateHighLoad.pdf) <br> 🌐 [Interactive HTML](results/private-cloud/high-load/PrivateHighLoad.html) | 📊 [Requests CSV](results/private-cloud/high-load/Locust_2026-04-20-15h49_locustfile.py_http___frontend_80_requests.csv) <br> ❌ [Failures CSV](results/private-cloud/high-load/Locust_2026-04-20-15h49_locustfile.py_http___frontend_80_failures.csv) <br> ⚠️ [Exceptions CSV](results/private-cloud/high-load/Locust_2026-04-20-15h49_locustfile.py_http___frontend_80_exceptions.csv) | 🖼️ [Dashboard 1](results/private-cloud/high-load/Screenshot%202026-04-20%20at%209.24.46%E2%80%AFPM.png) • [Dashboard 2](results/private-cloud/high-load/Screenshot%202026-04-20%20at%209.31.33%E2%80%AFPM.png) • [Dashboard 3](results/private-cloud/high-load/Screenshot%202026-04-20%20at%209.32.26%E2%80%AFPM.png) • [Dashboard 4](results/private-cloud/high-load/Screenshot%202026-04-20%20at%209.32.52%E2%80%AFPM.png) • [Dashboard 5](results/private-cloud/high-load/Screenshot%202026-04-20%20at%209.33.36%E2%80%AFPM.png) • [Dashboard 6](results/private-cloud/high-load/Screenshot%202026-04-20%20at%209.34.24%E2%80%AFPM.png) |

---

### 2. 🌐 Public Cloud Benchmarks (Microsoft Azure)
* 📄 **Single Node Overview Report:** [Public Cloud Single Node Report (PDF)](results/public-cloud/PublicCloud_SingleNode_Overview.pdf)
* 📄 **Multi-Node Overview Report:** [Public Cloud Multi Node Report (PDF)](results/public-cloud/PublicCloud_MultiNode_Overview.pdf)

#### 🔹 Single-Node Architecture
| Load Tier | PDF Summary | Interactive HTML Report |
| :--- | :--- | :--- |
| **Low Load** | 📄 [PublicSingleNodeLowLoad.pdf](results/public-cloud/single-node/PublicSingleNodeLowLoad.pdf) | 🌐 [PublicSingleNodeLowLoad.html](results/public-cloud/single-node/PublicSingleNodeLowLoad.html) |
| **Medium Load** | 📄 [PublicSingleNodeMedLoad.pdf](results/public-cloud/single-node/PublicSingleNodeMedLoad.pdf) | 🌐 [PublicSingleNodeMedLoad.html](results/public-cloud/single-node/PublicSingleNodeMedLoad.html) |
| **High Load** | 📄 [PublicSingleNodeHighLoad.pdf](results/public-cloud/single-node/PublicSingleNodeHighLoad.pdf) | 🌐 [PublicSingleNodeHighLoad.html](results/public-cloud/single-node/PublicSingleNodeHighLoad.html) |

#### 🔹 Multi-Node Architecture
| Load Tier | PDF Summary | Interactive HTML Report |
| :--- | :--- | :--- |
| **Low Load** | 📄 [PublicMultiNodeLowLoad.pdf](results/public-cloud/multi-node/PublicMultiNodeLowLoad.pdf) | 🌐 [PublicMultiNodeLowLoad.html](results/public-cloud/multi-node/PublicMultiNodeLowLoad.html) |
| **Medium Load** | 📄 [PublicMultiNodeMedLoad.pdf](results/public-cloud/multi-node/PublicMultiNodeMedLoad.pdf) | 🌐 [PublicMultiNodeMedLoad.html](results/public-cloud/multi-node/PublicMultiNodeMedLoad.html) |
| **High Load** | 📄 [PublicMultiNodeHighLoad.pdf](results/public-cloud/multi-node/PublicMultiNodeHighLoad.pdf) | 🌐 [PublicMultiNodeHighLoad.html](results/public-cloud/multi-node/PublicMultiNodeHighLoad.html) |

---

### 3. 🌐⚡ Multi-Cloud VPN Mesh Benchmarks (Azure + GCP via Tailscale)
* 📄 **Topology Report:** [Multi-Cloud Overview Report (PDF)](results/multi-cloud/MultiCloud_Overview.pdf)

| Load Tier | Locust Report | Telemetry Datasets (CSV) | Metric Screenshots |
| :--- | :--- | :--- | :--- |
| **Low Load** *(10 Users)* | 📄 [Report PDF](results/multi-cloud/low-load/MultiLowLoad.pdf) <br> 🌐 [Interactive HTML](results/multi-cloud/low-load/MultiLowLoad.html) | 📊 [Requests CSV](results/multi-cloud/low-load/requests_1776690810.6692605.csv) <br> ❌ [Failures CSV](results/multi-cloud/low-load/failures_1776690821.1594472.csv) <br> ⚠️ [Exceptions CSV](results/multi-cloud/low-load/exceptions_1776690823.170121.csv) | 🖼️ [Dashboard 1](results/multi-cloud/low-load/Screenshot%202026-04-20%20at%206.39.22%E2%80%AFPM.png) • [Dashboard 2](results/multi-cloud/low-load/Screenshot%202026-04-20%20at%206.39.43%E2%80%AFPM.png) • [Dashboard 3](results/multi-cloud/low-load/Screenshot%202026-04-20%20at%206.40.05%E2%80%AFPM.png) • [Dashboard 4](results/multi-cloud/low-load/Screenshot%202026-04-20%20at%206.40.21%E2%80%AFPM.png) • [Dashboard 5](results/multi-cloud/low-load/Screenshot%202026-04-20%20at%206.41.36%E2%80%AFPM.png) • [Dashboard 6](results/multi-cloud/low-load/Screenshot%202026-04-20%20at%206.42.39%E2%80%AFPM.png) |
| **Medium Load** *(50 Users)* | 📄 [Report PDF](results/multi-cloud/medium-load/MultiMedLoad.pdf) <br> 🌐 [Interactive HTML](results/multi-cloud/medium-load/MultiMedLoad.html) | 📊 [Requests CSV](results/multi-cloud/medium-load/requests_1776691873.3285656.csv) <br> ❌ [Failures CSV](results/multi-cloud/medium-load/failures_1776691880.9568708.csv) <br> ⚠️ [Exceptions CSV](results/multi-cloud/medium-load/exceptions_1776691883.1815479.csv) | 🖼️ [Dashboard 1](results/multi-cloud/medium-load/Screenshot%202026-04-20%20at%206.58.22%E2%80%AFPM.png) • [Dashboard 2](results/multi-cloud/medium-load/Screenshot%202026-04-20%20at%206.58.37%E2%80%AFPM.png) • [Dashboard 3](results/multi-cloud/medium-load/Screenshot%202026-04-20%20at%206.59.35%E2%80%AFPM.png) • [Dashboard 4](results/multi-cloud/medium-load/Screenshot%202026-04-20%20at%206.59.51%E2%80%AFPM.png) • [Dashboard 5](results/multi-cloud/medium-load/Screenshot%202026-04-20%20at%207.00.06%E2%80%AFPM.png) • [Dashboard 6](results/multi-cloud/medium-load/Screenshot%202026-04-20%20at%207.00.29%E2%80%AFPM.png) |
| **High Load** *(200 Users)* | 📄 [Report PDF](results/multi-cloud/high-load/MultiHighLoad.pdf) <br> 🌐 [Interactive HTML](results/multi-cloud/high-load/MultiHighLoad.html) | 📊 [Requests CSV](results/multi-cloud/high-load/requests_1776692816.114808.csv) <br> ❌ [Failures CSV](results/multi-cloud/high-load/failures_1776692821.7083304.csv) <br> ⚠️ [Exceptions CSV](results/multi-cloud/high-load/exceptions_1776692825.8215783.csv) | 🖼️ [Dashboard 1](results/multi-cloud/high-load/Screenshot%202026-04-20%20at%207.08.04%E2%80%AFPM.png) • [Dashboard 2](results/multi-cloud/high-load/Screenshot%202026-04-20%20at%207.15.05%E2%80%AFPM.png) • [Dashboard 3](results/multi-cloud/high-load/Screenshot%202026-04-20%20at%207.15.18%E2%80%AFPM.png) • [Dashboard 4](results/multi-cloud/high-load/Screenshot%202026-04-20%20at%207.15.32%E2%80%AFPM.png) • [Dashboard 5](results/multi-cloud/high-load/Screenshot%202026-04-20%20at%207.15.48%E2%80%AFPM.png) • [Dashboard 6](results/multi-cloud/high-load/Screenshot%202026-04-20%20at%207.16.11%E2%80%AFPM.png) |

---

## 🛠️ Tech Stack & Infrastructure Tools

* **Infrastructure & Hosting:** Microsoft Azure (AKS/VMs), Google Cloud Platform (GCP), IITD Baadal Cloud.
* **Orchestration:** Kubernetes (`kubeadm`), K3s Edge Kubernetes.
* **Networking Mesh:** Tailscale VPN Mesh, Flannel CNI, Cloudflare Tunnels, Split-Horizon Proxy Bypass.
* **Observability & Monitoring:** Prometheus, Grafana, Node Exporter, PromQL metric analytics.
* **Load Injection & Benchmarking:** Locust (Distributed user workload simulation).
