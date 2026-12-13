<p align="center">
  <img src="assets/banner.svg" alt="Awesome Containerized Data Runtime - Curated Open-Source and SaaS Platforms for Data, Analytics, and AI in Containers" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Containerized-Data-Runtime/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Containerized-Data-Runtime?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Containerized-Data-Runtime/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Containerized-Data-Runtime?style=flat-square&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Containerized Data Runtime

> **Top Containerized Data Runtime Platforms (Open-Source & SaaS)**  
> A curated, SEO-indexed directory of the best **containerized data platforms, Kubernetes data runtimes, serverless GPU/AI compute engines, and MLOps infrastructure** — with a strong focus on **open-source** and self-hostable solutions. 🌟

Modern data engineering and AI teams increasingly run **Apache Spark, Ray, distributed ML training, LLM inference, and serverless data pipelines** inside containers. Commercial SaaS offerings such as **Databricks Container Services, Modal, Anyscale, Amazon ECS, Google Cloud Run, and Chainguard** provide managed experiences, while a rich open-source ecosystem (**Kubernetes, Ray + KubeRay, Spark Operator, KServe, BentoML, Airflow, MinIO, Iceberg**) lets you build portable, vendor-neutral runtimes under your own control.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [💡 Architecture Recipes](#-architecture-recipes)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global containerized data, cloud-native analytics, and AI runtime market is estimated at **$45B–$65B+ annually** (spanning container orchestration, serverless compute, managed Kubernetes, and cloud data/AI platforms) and is growing rapidly with enterprise GenAI adoption. The sector is **moderately concentrated at the infrastructure layer**—dominated by hyperscalers (AWS, Google Cloud, Microsoft Azure) and major data/AI platforms (Databricks)—while remaining **highly fragmented at the developer, serverless GPU, and specialized MLOps runtime layers** (Modal, Anyscale, Chainguard, Spectro Cloud).

---

## ☁️ SaaS / Hosted Platforms

Commercial and managed containerized data, analytics, and AI compute platforms, **sorted by company size (revenue / valuation, descending)**:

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

---

## 🛠️ Open-Source GitHub Projects

Open-source building blocks for containerized data, analytics, and AI runtimes — **sorted by GitHub_Stars (descending)**:

- **[kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes/kubernetes?style=social&color=white)](https://github.com/kubernetes/kubernetes/stargazers)  
  The de-facto open-source container orchestrator and foundation for modern containerized data platforms.

- **[minio/minio](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, S3-compatible open-source object storage widely paired with containerized Spark, Trino, and AI/ML pipelines.

- **[apache/airflow](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Leading open-source workflow orchestrator with native `KubernetesExecutor` and `KubernetesPodOperator` support.

- **[apache/spark](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Unified distributed data processing engine with native Kubernetes scheduler support.

- **[ray-project/ray](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Unified framework for scaling AI, distributed Python, reinforcement learning, and data workloads.

- **[firecracker-microvm/firecracker](https://github.com/firecracker-microvm/firecracker)** [![GitHub_Stars](https://img.shields.io/github/stars/firecracker-microvm/firecracker?style=social&color=white)](https://github.com/firecracker-microvm/firecracker/stargazers)  
  Secure, fast microVM virtualization technology powering modern serverless and sandbox container runtimes.

- **[mlflow/mlflow](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Open-source platform for managing the end-to-end machine learning lifecycle, experiment tracking, and containerized model deployment.

- **[apache/flink](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Stateful stream and batch data processing engine with native Kubernetes integration.

- **[PrefectHQ/prefect](https://github.com/PrefectHQ/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Modern Pythonic workflow orchestration engine with first-class Docker and Kubernetes workers.

- **[GoogleContainerTools/distroless](https://github.com/GoogleContainerTools/distroless)** [![GitHub_Stars](https://img.shields.io/github/stars/GoogleContainerTools/distroless?style=social&color=white)](https://github.com/GoogleContainerTools/distroless/stargazers)  
  Minimal, language-focused container base images with a dramatically reduced attack surface.

- **[containerd/containerd](https://github.com/containerd/containerd)** [![GitHub_Stars](https://img.shields.io/github/stars/containerd/containerd?style=social&color=white)](https://github.com/containerd/containerd/stargazers)  
  Industry-standard, CNCF-graduated container runtime used by Kubernetes.

- **[argoproj/argo-workflows](https://github.com/argoproj/argo-workflows)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-workflows?style=social&color=white)](https://github.com/argoproj/argo-workflows/stargazers)  
  Container-native workflow engine for orchestrating parallel data and ML jobs on Kubernetes.

- **[dagster-io/dagster](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Asset-oriented data orchestrator with native Kubernetes and Docker run launchers.

- **[kubeflow/kubeflow](https://github.com/kubeflow/kubeflow)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/kubeflow?style=social&color=white)](https://github.com/kubeflow/kubeflow/stargazers)  
  Comprehensive machine learning toolkit for Kubernetes covering pipelines, notebooks, and distributed training.

- **[trinodb/trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Fast distributed SQL query engine for big data analytics, commonly deployed on Kubernetes.

- **[triton-inference-server/server](https://github.com/triton-inference-server/server)** [![GitHub_Stars](https://img.shields.io/github/stars/triton-inference-server/server?style=social&color=white)](https://github.com/triton-inference-server/server/stargazers)  
  NVIDIA Triton high-performance inference server supporting multi-framework models, dynamic batching, and GPU optimization.

- **[apache/iceberg](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open table format for huge analytic datasets, widely used with containerized Spark, Trino, and Flink.

- **[delta-io/delta](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source storage framework enabling Lakehouse architectures with ACID transactions.

- **[bentoml/BentoML](https://github.com/bentoml/BentoML)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers)  
  Open-source model packaging and serving framework for building and shipping production AI inference services.

- **[flyteorg/flyte](https://github.com/flyteorg/flyte)** [![GitHub_Stars](https://img.shields.io/github/stars/flyteorg/flyte?style=social&color=white)](https://github.com/flyteorg/flyte/stargazers)  
  Kubernetes-native workflow automation platform for mission-critical data and ML pipelines.

- **[kserve/kserve](https://github.com/kserve/kserve)** [![GitHub_Stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  Standardized serverless ML inference platform on Kubernetes supporting autoscaling and canary rollouts.

- **[knative/serving](https://github.com/knative/serving)** [![GitHub_Stars](https://img.shields.io/github/stars/knative/serving?style=social&color=white)](https://github.com/knative/serving/stargazers)  
  Kubernetes-based serverless container platform with scale-to-zero and request-driven autoscaling.

- **[cri-o/cri-o](https://github.com/cri-o/cri-o)** [![GitHub_Stars](https://img.shields.io/github/stars/cri-o/cri-o?style=social&color=white)](https://github.com/cri-o/cri-o/stargazers)  
  Lightweight, OCI-compliant container runtime specifically built for Kubernetes.

- **[kubeflow/spark-operator](https://github.com/kubeflow/spark-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/spark-operator?style=social&color=white)](https://github.com/kubeflow/spark-operator/stargazers)  
  Kubernetes operator for managing the lifecycle of Apache Spark applications declaratively.

- **[ray-project/kuberay](https://github.com/ray-project/kuberay)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/kuberay?style=social&color=white)](https://github.com/ray-project/kuberay/stargazers)  
  Kubernetes operator to simplify deploying and managing Ray clusters, jobs, and services.

- **[okd-project/okd](https://github.com/okd-project/okd)** [![GitHub_Stars](https://img.shields.io/github/stars/okd-project/okd?style=social&color=white)](https://github.com/okd-project/okd/stargazers)  
  Community distribution of Kubernetes that powers Red Hat OpenShift.

---

## 💡 Architecture Recipes

> **Quick Stack Recommendations:**
> - 🏗️ **Databricks-like Lakehouse:** Kubernetes + Spark Operator + Apache Iceberg / Delta Lake + MinIO + Ray (via KubeRay)
> - 🤖 **Anyscale-like Distributed Python/AI:** Ray + KubeRay + Triton / KServe
> - ⚡ **Modal / Cloud Run Serverless:** Knative Serving or Kubernetes Jobs with KEDA scale-to-zero
> - 🔒 **Hardened Container Supply Chain:** Google Distroless + automated rebuild & SBOM scanning pipelines

---

## 🤝 How to Contribute

Contributions are welcome and encouraged!

1. Fork the repository
2. Add a new tool under the appropriate section (keep SaaS and Open-Source strictly separate)
3. Use the same format: **Name** + Stars_Badge (for open-source) — concise description
4. Prefer actively maintained projects with clear documentation and Kubernetes-native support
5. Submit a Pull Request

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Containerized-Data-Runtime&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Containerized-Data-Runtime&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Containerized Data Runtime**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** it to build your own stack
- 📢 **Sharing** it with your data engineering & MLOps community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

This is a community-curated list for informational and educational purposes only. Inclusion does not constitute an endorsement. Running production data workloads on open-source container platforms requires expertise in Kubernetes operations, security hardening, networking, storage, and monitoring. Always evaluate licenses, operational complexity, and total cost of ownership before migrating critical pipelines.
