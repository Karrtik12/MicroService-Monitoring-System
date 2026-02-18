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

### Phase 1: Public Cloud Migration (In Progress) ☁️
* **Objective:** Replicate the current private cloud (Baadal) setup on a major public cloud provider (**AWS/Azure**).
* **Tasks:**
    * Provision EKS (AWS) or AKS (Azure) clusters.
    * Configure cloud-native load balancers (ALB/ELB) to replace metal, on-prem solutions.
    * Benchmark performance differences between Private vs. Public cloud infrastructure.

### Phase 2: Hybrid Cloud Orchestration 🌐
* **Objective:** Establish a unified Hybrid Cloud environment connecting **Baadal (Private)** and **AWS (Public)**.
* **Tasks:**
    * Implement secure VPN/Direct Connect tunnels between on-premise and public cloud VPCs.
    * Configure **Federated Kubernetes** to manage clusters across both environments.
    * Test failover scenarios: shifting traffic from Private to Public cloud during simulated on-prem outages.

### Phase 3: AI-Integrated Observability (AIOps) 🤖
* **Objective:** Incorporate Artificial Intelligence to enhance load testing and monitoring analysis.
* **Tasks:**
    * **Intelligent Load Induction:** Replace static Locust scripts with **Reinforcement Learning (RL)** agents that mimic unpredictable, human-like navigation paths to stress-test edge cases.
    * **Predictive Analytics:** Train ML models on Prometheus time-series data to predict resource exhaustion (CPU/Memory) *before* it happens, enabling proactive auto-scaling.