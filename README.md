# Awesome-Containerized-Data-Runtime

# Awesome Containerized Data Runtime 🌟



> **Top Containerized Data Runtime (Opensource)**  

> A curated list of the best platforms and tools for running data, analytics, and AI workloads in containers — with a strong focus on **open-source** and self-hostable solutions.  

> 🌟 **Star if you like it!** 🌟



Modern data platforms increasingly run Spark, Ray, ML training, inference, and serverless data jobs inside containers. Commercial offerings such as Databricks Container Services, Modal, Anyscale, Amazon ECS, Google Cloud Run, and Chainguard provide polished managed experiences, while a rich open-source ecosystem (Kubernetes, Ray + KubeRay, Spark Operator, KServe, BentoML, Stackable, and more) lets you build equivalent or more flexible runtimes under your own control.



This list prioritizes **open-source GitHub projects and self-hostable tools** while keeping SaaS/hosted platforms clearly separated.



## Table of Contents



- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS / Hosted Platforms



These are popular commercial / managed containerized data and compute platforms:



| Platform | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon ECS](https://aws.amazon.com/ecs/)** | AWS Elastic Container Service for running containerized applications and data jobs. | Fargate: ~$0.04048/vCPU-hr + ~$0.004445/GB-hr (Linux/x86, us-east-1); EC2 launch type: pay for underlying EC2 instances. | **No Fargate free tier**; 20 GB ephemeral storage/task included. General AWS Free Tier offers 750 hrs/mo of `t2.micro`/`t3.micro` EC2 for 12 months. | ~$184B annualized revenue run rate (AWS) |
| **[Google Cloud Run](https://cloud.google.com/run)** | Fully managed serverless containers with scale-to-zero. | ~$0.000018/vCPU-sec (~$0.065/vCPU-hr) + ~$0.000002/GiB-sec (~$0.0072/GiB-hr) beyond free tier. | **Always-free monthly:** 180,000 vCPU-sec, 360,000 GiB-sec, and 2M requests (request-based); or 240,000 vCPU-sec and 450,000 GiB-sec (instance-based). | ~$58B+ annualized revenue run rate (Google Cloud) |
| **Managed Kubernetes offerings (EKS, GKE, AKS)** | Cloud-provider hosted control planes commonly used as the foundation for containerized data runtimes. | **EKS / GKE:** $0.10/cluster/hr (~$73/mo) + worker nodes.<br>**AKS:** $0.10/cluster/hr (Standard) + worker nodes. | **EKS:** No free tier.<br>**GKE:** $74.40/mo credit (covers 1 zonal/Autopilot cluster).<br>**AKS:** Free tier ($0/hr control plane, up to ~1,000 nodes, no financial SLA). | $58B–$184B+ cloud revenue (AWS / Google / Microsoft) |
| **[Databricks Container Services](https://www.databricks.com/)** | Managed container runtime for custom environments on Databricks clusters (Spark + AI workloads). | Starts at ~$0.07/DBU (AI/ML), ~$0.15/DBU (Data Engineering/Jobs), ~$0.22/DBU (SQL) + cloud VM costs. | **14-day free trial** with ~$400 in platform credits (underlying cloud VM/storage costs still apply). | $190B valuation ($7B+ ARR) |
| **[Red Hat OpenShift](https://www.redhat.com/en/technologies/cloud-computing/openshift)** | Enterprise Kubernetes platform with strong data and AI integrations. | ROSA / Managed: starts at ~$0.171/hr per 4 vCPUs (~$0.076/hr 3-yr reserved) + cloud infra fees. | **60-day free trial** (up to 40 vCPUs, 1 cluster; requires own AWS/GCP account for infra) + free Developer Sandbox. | $34B acquisition by IBM (multi-billion ARR) |
| **[Modal](https://modal.com/)** | Serverless Python/GPU platform optimized for data, ML, and AI workloads. | Starter: $0/mo base + per-second CPU/memory/GPU billing; Team: starts at $250/mo + compute. | **Always-free Starter:** $30/month in free compute credits (resets monthly), up to 3 workspace seats. | $15.75B valuation ($1B+ ARR) |
| **[Chainguard](https://www.chainguard.dev/)** | Hardened, minimal, continuously rebuilt container images with strong supply-chain security. | Team: $500/mo; Containers Catalog: starts at ~$19,000/yr. | **Always-free Starter:** Up to 5 container images per org, up to 100 GB/mo private downloads (excludes CVE SLAs & FIPS). | $3.5B valuation ($100M+ ARR) |
| **[Docker Hub](https://hub.docker.com/)** | Leading public container registry and related developer services. | Pro: $9/user/mo (annual) or $11/mo; Team: $15/user/mo (annual); Business: $24/user/mo. | **Always-free Personal:** 200 pulls/6 hrs (authenticated; 100 pulls/6 hrs unauthenticated); commercial use limited to <250 employees & <$10M revenue. | ~$2.1B+ valuation |
| **[Anyscale](https://www.anyscale.com/)** | Managed Ray platform for distributed Python and AI applications. | Usage-based & committed-use enterprise contracts (Hosted or BYOC). | **Free trial:** $100 in free starting credits for new accounts (no ongoing free tier once exhausted). | ~$1.65B acquisition valuation ($100M ARR) |
| **[Spectro Cloud](https://www.spectrocloud.com/)** | Multi-cluster Kubernetes management platform (Palette) with declarative stacks. | Quote-based: billed per kilocore-hour (cloud/VM), per managed node (edge/bare metal), or per GPU (PaletteAI). | **30-day free trial** with full features (after 30 days, clusters keep running but management/scaling is locked). | $1B+ valuation ($10M–$50M est. ARR) |



## Open-Source GitHub Projects



Open-source alternatives and building blocks for containerized data, analytics, and AI runtimes. These give you full control and portability.



### Core Container Orchestration & Runtimes



- **[kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)**  

  The de-facto open-source container orchestrator. Foundation for almost every modern containerized data platform.



- **[containerd/containerd](https://github.com/containerd/containerd)** & **[cri-o/cri-o](https://github.com/cri-o/cri-o)**  

  Industry-standard container runtimes used by Kubernetes.



- **[okd-project/okd](https://github.com/okd-project/okd)** (OKD)  

  Community distribution of OpenShift — the closest open-source counterpart to commercial OpenShift.



### Distributed Data & AI Compute Engines



- **[ray-project/ray](https://github.com/ray-project/ray)** + **[ray-project/kuberay](https://github.com/ray-project/kuberay)**  

  Unified framework for scaling Python and AI workloads. KubeRay is the official Kubernetes operator for running Ray clusters, jobs, and services. Primary open-source alternative to Anyscale.



- **[apache/spark](https://github.com/apache/spark)** + Spark on Kubernetes Operator  

  The classic distributed data processing engine. Native Kubernetes support + community operators make it a core building block for containerized data platforms (closest open equivalent to Databricks runtime components).



- **[kserve/kserve](https://github.com/kserve/kserve)**  

  Kubernetes-native model serving platform (formerly KFServing). Supports multi-framework inference with autoscaling and canary rollouts.



- **[bentoml/BentoML](https://github.com/bentoml/BentoML)**  

  Open-source model packaging and serving framework. Build, ship, and run production-ready inference services (self-hosted or on any Kubernetes).



- **[triton-inference-server/server](https://github.com/triton-inference-server/server)** (NVIDIA Triton)  

  High-performance open-source inference server supporting multiple frameworks, dynamic batching, and GPU optimization.



### Serverless & Sandbox-style Container Platforms



- **Knative** ([knative/serving](https://github.com/knative/serving))  

  Kubernetes-based platform for serverless containers (scale-to-zero, request-driven). Strong open-source alternative pattern to Cloud Run / Modal-style workloads.



- **Firecracker-related projects** (e.g. community Firecracker microVM platforms)  

  Lightweight virtual machines used by many modern serverless and sandbox runtimes.



### Full Data Platforms on Kubernetes



- **[stackabletech/stackable-operator](https://github.com/stackabletech)** (Stackable Data Platform)  

  Open-source data platform that runs Apache Spark, Kafka, Trino, Airflow, and more on Kubernetes with consistent operators and security.



- **Apache Airflow**, **Dagster**, **Prefect**, **Flyte**, **Argo Workflows**  

  Leading open-source orchestrators that natively support containerized tasks and Kubernetes executors — essential for production data pipelines.



### Secure & Minimal Container Images



- Google Distroless images, Alpine-based images, and community hardened image projects  

  Lightweight, low-attack-surface base images commonly used as open-source alternatives or complements to commercial hardened catalogs (Chainguard-style).



- **Docker Official Images** and community-maintained secure base images  

  Widely used, transparent, and auditable foundations for data runtimes.



### Other Notable Projects



- **KubeFlow**, **MLflow**, **Kubeflow Training Operator**, and related ML-on-Kubernetes tools  

- **MinIO**, **Apache Iceberg**, **Delta Lake** (open table formats) often paired with containerized Spark/Ray runtimes  

- Community operators for Trino, Flink, Kafka, etc., that turn Kubernetes into a full data runtime



> **Tip**:  

> - For a Databricks-like experience → Kubernetes + Spark Operator + Iceberg/Delta + Ray (via KubeRay).  

> - For Anyscale-like distributed Python/AI → Ray + KubeRay.  

> - For Modal / Cloud Run style serverless → Knative or pure Kubernetes Jobs + scale-to-zero patterns.  

> - For secure base images → Distroless + your own rebuild pipeline or community hardened catalogs.



## How to Contribute



Contributions are welcome and encouraged!



1. Fork the repository

2. Add a new tool under the appropriate section (keep SaaS and Open-Source strictly separate)

3. Use the same format: **Name** — short description + key features + license/link

4. Prefer actively maintained projects with clear documentation and Kubernetes-native support

5. Submit a Pull Request



Please keep descriptions neutral and factual. Open-source and self-hostable projects are the primary focus of this list.



## Disclaimer



This is a community-curated list for informational and educational purposes only.  

Inclusion does not constitute an endorsement.  



Running production data workloads on open-source container platforms requires expertise in Kubernetes operations, security hardening, networking, storage, and monitoring. Always evaluate licenses, operational complexity, and total cost of ownership before migrating critical pipelines.



Commercial platforms offer convenience, support, and integrated features; open-source stacks offer maximum control, portability, and cost flexibility.



---



**Made with ❤️ for the open-source data & cloud-native community**  

If this list helped you, please ⭐ the repo!
