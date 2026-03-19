# Microservices Monitoring & Load Testing Framework 🌩️📈

## 📌 Overview
This cornerstone project demonstrates a robust, cloud-native environment for hosting, monitoring, and stress-testing a microservices-based e-commerce application. Hosted on a **Baadal Cloud VM**, the system utilizes **Kubernetes** for orchestration and a modern observability stack to ensure high availability and performance under load.

## 🏗️ Architecture
The project is built on a **Microservices Architecture** using the **Google Online Boutique** demo as the base application.
* **Infrastructure:** Baadal Cloud VM (Linux/Ubuntu)
* **Orchestration:** Kubernetes (K8s) Cluster
* **Application:** 11+ Microservices (Golang, C#, Node.js, Python, Java)
* **Observability:** Prometheus (Metrics Database) & Grafana (Visualization)
* **Testing:** Locust (Load Injection)

## 🚀 Key Features
* **Container Orchestration:** Fully containerized deployment using Docker and Kubernetes, managing pods, services, and deployments for 11 distinct microservices (e.g., Cart, Checkout, Payment, Frontend).
* **Real-Time Monitoring:**
    * **Prometheus:** Configured to scrape metrics from Kubernetes nodes and pods.
    * **Grafana:** Custom dashboards visualizing critical KPIs like **CPU Usage**, **Memory Consumption**, **Network I/O**, and **Pod Health**.
* **Load Balancing & Traffic Injection:**
    * Utilized **Locust** to simulate realistic user traffic patterns (browsing, adding to cart, checkout).
    * Validated the Kubernetes Service Load Balancer's ability to distribute traffic evenly across pods.
* **Resilience Testing:** Conducted stress tests to identify bottlenecks and observe Kubernetes' **Horizontal Pod Autoscaling (HPA)** in action.

## 🛠️ Tech Stack
* **Cloud Platform:** Baadal VM (IIT Delhi Cloud)
* **Containerization:** Docker, Kubernetes
* **Monitoring:** Prometheus, Grafana
* **Load Testing:** Locust (Python-based)
* **App:** Google Online Boutique (gRPC, REST APIs)

## 📊 Experimental Workflow
1.  **Cluster Setup:** Provisioned the Kubernetes cluster on the VM.
2.  **Deployment:** Deployed the microservices manifest (YAML) to the namespace.
3.  **Instrumentation:** Deployed Prometheus and Grafana via Helm charts/manifests.
4.  **Baseline Monitoring:** Established baseline metrics for idle state.
5.  **Load Injection:** Launched Locust workers to spawn **1,000+ users** with a hatch rate of 50 users/sec.
6.  **Analysis:** Monitored Grafana dashboards to observe:
    * Latency spikes during high load.
    * Container restarts or crashes.
    * Load balancer throughput.

## 📸 Snapshots
*(You can add screenshots of your Grafana Dashboards and Locust graphs here)*

## 🗺️ Project Roadmap & Future Scope

### Phase 1: Private Cloud Baseline ✅ `Completed`
* **Objective:** Establish a fully observable, production-grade microservices environment on IIT Delhi's private Baadal Cloud.
* **Achievements:**
    * Provisioned a Kubernetes cluster on a Baadal VM and deployed all 11 Google Online Boutique microservices.
    * Integrated Prometheus and Grafana with Node Exporter for real-time dashboards covering CPU saturation, memory utilization, disk & network I/O, and pod health.
    * Executed distributed load testing with Locust, simulating 1,000+ concurrent users to validate Kubernetes Load Balancing efficiency and cluster resilience.
    * Engineered a Split-Horizon proxy bypass and Cloudflare Tunnel to expose cluster ports for external access and remote validation.

---

### Phase 2: Public Cloud Migration 🔄 `In Progress`
* **Objective:** Port the private cloud setup to major public cloud providers and benchmark performance differences.
* **Tasks:**
    * Provision managed Kubernetes clusters on **AWS (EKS)**, **Azure (AKS)**, and/or **GCP (GKE)**.
    * Configure cloud-native load balancers (ALB/ELB) and compare behavior against the on-prem Baadal setup.
    * Replicate the full observability stack (Prometheus + Grafana) on public cloud infrastructure.
    * Conduct comparative performance benchmarks: Private Cloud vs. Public Cloud under equivalent load conditions.

---

### Phase 3: Hybrid Cloud Orchestration 🌐 `Planned`
* **Objective:** Bridge the private Baadal infrastructure and public cloud instances into a unified Hybrid Cloud environment.
* **Tasks:**
    * Implement secure VPN / Direct Connect tunnels between on-premise Baadal VPCs and public cloud VPCs.
    * Configure a **Federated Kubernetes control plane** to orchestrate workloads across both environments from a single interface.
    * Run multi-variable stress tests comparing resilience across Private, Public, and Hybrid deployments under varying stochastic loads and resource constraints.
    * Test failover scenarios: seamlessly shifting traffic from Private to Public cloud during simulated on-prem outages.

---

### Phase 4: Cloud–Edge & IoT Extension 📡 `Planned`
* **Objective:** Extend the benchmark framework beyond traditional cloud environments to Cloud–Edge and IoT ecosystems.
* **Tasks:**
    * Adapt the microservices deployment model to edge nodes with constrained compute and memory resources.
    * Enable joint analysis of computing, networking, and communication behaviors across cloud, edge, and IoT layers.
    * Evaluate latency, throughput, and reliability tradeoffs unique to edge-heavy workloads compared to centralized cloud deployments.
    * Develop workload profiles representative of real-world IoT data ingestion and processing patterns.

---

### 💡 Future Work: AI-Integrated Observability (AIOps)
* **Objective:** Incorporate Artificial Intelligence to enhance load testing realism and monitoring intelligence.
* **Intelligent Load Induction:** Replace static Locust scripts with **Reinforcement Learning (RL)** agents that mimic unpredictable, human-like navigation paths to stress-test edge cases and rare failure scenarios.
* **Predictive Analytics:** Train ML models on Prometheus time-series data to predict resource exhaustion (CPU/Memory) *before* it happens, enabling proactive auto-scaling and reducing reactive incident response.
* **Anomaly Detection:** Integrate unsupervised learning to detect subtle performance degradations across the microservice mesh that threshold-based alerts would miss.
