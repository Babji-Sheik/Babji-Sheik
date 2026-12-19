# Babji Sheik

**Infrastructure, Platform & GPU Computing Engineer**

I engineer and operate the infrastructure behind distributed workloads, from NVIDIA DGX and GPU-enabled Kubernetes to the systems that deliver and recover production changes. I focus on the boundaries where failures propagate: compute capacity, scheduling, identity, networking, and software delivery.

## Engineering domains

### 🖥️ Accelerated compute
I operate NVIDIA DGX and GPU-enabled Kubernetes environments, troubleshooting scheduling and connectivity, recovering GPU node pools, and working through capacity issues across on-demand and Spot compute. My research computing experience includes JupyterHub and Flyte.

### Kubernetes and cloud-native systems
I plan and validate production upgrades and node-pool migrations across GKE and AKS. For staged Istio upgrades and workload rollouts, I check compatibility, endpoint health, and traffic flow across environments before expanding the change.

### Declarative infrastructure
I use Terraform and Pulumi to manage infrastructure through provider upgrades, state migrations, and reconciliation. I use Python and API integrations to validate changes before merge and automate repeatable operational work.

### Developer platforms and delivery
I work across Kubernetes-based GitLab Runner infrastructure, deployment controllers, and the artifact registries that connect builds to releases. Helm upgrade validation, rollback tests, pipeline observability, and Renovate help keep delivery predictable as dependencies and build environments change.

### Reliability, networking, and security
I trace production incidents across capacity, control-plane state, network paths, and workload health. My security work includes Kubernetes authentication, Microsoft Entra ID federation, RBAC and workload identity, and software supply-chain controls such as image signing and vulnerability scanning.

## Engineering approach

When a system is unfamiliar, I map its dependencies and trace the failing path before making changes. I design production changes with a limited rollout, observable checkpoints, and a tested recovery path. In design reviews, I weigh reliability and security alongside operational complexity and the work developers need to do to ship safely.

## Selected public projects

- [Kubernetes lab](https://github.com/Babji-Sheik/kubernetes) — A containerized service on Minikube with Deployment and Service manifests and local networking and troubleshooting notes.
- [Shop API](https://github.com/Babji-Sheik/shop-api) — A TypeScript backend project with REST and GraphQL interfaces, caching, and separate persistence and search components.

[Portfolio](https://babjisheik.vercel.app/) · [Technical writing](https://dev.to/babjisheik)
