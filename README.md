# PFE – DevSecOps CI/CD & GitOps

> Building an automated, centralized DevSecOps CI/CD pipeline with GitLab CE, Kubernetes/K3s, FluxCD, and DefectDojo.

Final-year engineering project (PFE) built around a **self-hosted** infrastructure, aiming to automate the development lifecycle, embed security into the CI/CD pipeline, and deploy a Spring Boot application across multiple Kubernetes environments following a **GitOps** approach.

---

## Architecture

![Project Architecture](docs/Architecture.png)

```text
                         Developer
                             │
                             ▼
                        GitLab CE
                             │
                             ▼
                       GitLab CI/CD
                             │
             ┌───────────────┼────────────────┐
             │               │                │
             ▼               ▼                ▼
           Build        Security Scans     Quality
             │               │
             │       ┌───────┼────────┐
             │       │       │        │
             │      SAST   Secrets   Container
             │                       Scanning
             │
             │                  DAST / OWASP ZAP
             │                       │
             │                       ▼
             │                   DefectDojo
             │
             ▼
      GitLab Container Registry
             │
             ▼
       GitOps Repository
             │
             ▼
           FluxCD
             │
             ▼
          K3s Cluster
             │
     ┌───────┼────────┬─────────┐
     ▼       ▼        ▼         ▼
    dev     test    preprod    prod
```

### Architecture principles

- **GitLab CE** centralizes source code, CI/CD, and the Container Registry.
- **GitLab Runner** executes the CI/CD jobs.
- **GitLab CI/CD** automates the build, quality checks, and security scans.
- **DefectDojo** centralizes results from the various security tools.
- **FluxCD** ensures continuous deployment following the GitOps principle.
- **K3s/Kubernetes** hosts the application across four environments.
- Deployment is **pull-based**: FluxCD retrieves the desired state from Git and reconciles it with the cluster.
- **Git is the single source of truth** for the application's desired state and deployment configuration.

---

## CI/CD & DevSecOps Pipeline

The pipeline embeds security controls directly into the CI/CD cycle:

```text
Commit / Push
     │
     ▼
┌───────────────┐
│ Build & Image │
└───────┬───────┘
        │
        ├──► SAST
        ├──► Secret Detection
        ├──► Container Scanning
        ├──► DAST / OWASP ZAP
        │
        ▼
GitLab Container Registry
        │
        ▼
GitOps Repository
        │
        ▼
      FluxCD
        │
        ▼
   K3s / Kubernetes
```

### Security controls

| Control | Purpose |
|---|---|
| SAST / Semgrep | Detect vulnerabilities in source code |
| Secret Detection | Detect exposed secrets or credentials |
| Container Scanning | Analyze Docker image vulnerabilities |
| DAST / OWASP ZAP | Security testing on the deployed application |
| DefectDojo | Centralize and track security findings |
| TLS / HTTPS | Secure communications |
| GitLab Protected / Masked Variables | Secure handling of sensitive variables |
| SSH deploy key | Secure authentication for GitOps operations |

Security is thus embedded into the development cycle and the pipeline itself, rather than being handled only after deployment.

---

## GitOps

The project clearly separates **CI** from **deployment**.

### CI — GitLab CI/CD

GitLab CI/CD is responsible for:

- building the application;
- building and publishing the Docker image;
- running quality checks;
- running security scans;
- producing reports;
- updating the desired state in the GitOps repository.

### CD — FluxCD

FluxCD is responsible for deployment:

```text
GitLab CI
    │
    │ update desired state
    ▼
GitOps Repository
    │
    │ pull / reconciliation
    ▼
FluxCD
    │
    ▼
K3s Cluster
```

FluxCD watches the GitOps repository and automatically reconciles the cluster state with the state declared in Git.

This approach keeps **Git as the source of truth** and relies on a **pull-based** deployment model.

---

## Kubernetes Environments

The application is organized across four environments:

| Environment | Namespace | Replicas | Purpose |
|---|---|---:|---|
| Development | `dev` | 1 | Development |
| Testing | `test` | 1 | Testing and validation |
| Pre-production | `preprod` | 2 | Validation close to production |
| Production | `prod` | 2 | Final deployment |

Each environment has its own Kubernetes manifests and can be managed independently through GitOps.

---

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── .env.example
├── .gitlab-ci.yml
├── docker-compose.yaml
│
├── defectdojo/                 # Git submodule – official DefectDojo
│
├── kubernetes/
│   ├── dev/
│   ├── test/
│   ├── preprod/
│   └── prod/
│
├── gitops-dashboard/
│   └── flux_gitops_ui.html
│
└── docs/
    └── Architecture.png
```

### Main files and directories

- `.gitlab-ci.yml`: CI/CD pipeline and security controls.
- `docker-compose.yaml`: self-hosted GitLab / Runner / DefectDojo infrastructure.
- `.env.example`: configuration template with no secrets.
- `kubernetes/`: Kubernetes manifests organized by environment.
- `gitops-dashboard/`: static interface presenting the GitOps architecture.
- `docs/`: documentation and architecture diagrams.
- `defectdojo/`: submodule pointing to the official DefectDojo repository.

---

## Security and Secrets Management

No real secret is committed to this repository.

Sensitive items are deliberately excluded from Git:

- passwords;
- private SSH keys;
- private certificates;
- API tokens;
- Container Registry credentials;
- sensitive environment variables;
- GitLab persistent data;
- local Runner configuration.

Secrets are injected via:

- a local, non-versioned `.env` file;
- GitLab CI/CD variables marked **Protected** and **Masked**;
- SSH keys used through the pipeline's secure mechanisms.

The `.env.example` file only provides the names and example values needed for configuration.

---

## DefectDojo

DefectDojo is integrated into the project as a **Git submodule**, so that the official project code stays separate from the PFE-specific code.

The official repository is used as the source for the Docker installation of DefectDojo.

### Initializing the submodule

To clone the project along with DefectDojo:

```bash
git clone --recurse-submodules <REPOSITORY_URL>
cd <PROJECT_DIRECTORY>
```

If the project was already cloned without submodules:

```bash
git submodule update --init --recursive
```

The resulting directory is:

```text
defectdojo/
├── Dockerfile.django-debian
├── Dockerfile.nginx-debian
├── docker/
├── dojo/
├── nginx/
└── ...
```

The main `docker-compose.yaml` can then reference the official Dockerfiles present in `./defectdojo`.

> DefectDojo's source code is not rewritten or duplicated in this project: it is referenced via a submodule to keep a clear separation between the external dependency and the PFE-specific configuration.

---

## Installation

### 1. Clone the project

```bash
git clone --recurse-submodules <REPOSITORY_URL>
cd <PROJECT_DIRECTORY>
```

### 2. Configure the environment

```bash
cp .env.example .env
```

Then fill in the values matching your local environment.

### 3. Start the infrastructure

```bash
docker compose up -d
```

### 4. Configure the GitLab Runner

Register the Runner with the GitLab instance:

```bash
gitlab-runner register
```

Then configure the protected and masked CI/CD variables required by the pipeline.

### 5. Deployment

Once the pipeline has run:

```text
GitLab CI
    ↓
Security scans
    ↓
Container Registry
    ↓
GitOps Repository
    ↓
FluxCD
    ↓
K3s
```

---

## GitOps Dashboard

The file:

```text
gitops-dashboard/flux_gitops_ui.html
```

is a **static demo and presentation interface** for the GitOps architecture.

It presents in particular:

- the four environments;
- the FluxCD components;
- the GitLab CI → GitOps → FluxCD → Kubernetes flow;
- the main DevSecOps controls;
- useful commands for checking FluxCD;
- the repository structure.

> The dashboard does not query the Kubernetes API directly and therefore does not provide a real-time cluster state. The statuses shown represent the environments configured in the architecture.

To get the actual cluster state, use in particular:

```bash
flux get all -A
```

```bash
kubectl get kustomizations -n flux-system
```

```bash
kubectl get gitrepositories -n flux-system
```

---

## Limitations and Context

This project was built in a lab / PFE environment.

Some configurations are tailored to a self-hosted demo infrastructure and do not necessarily represent a production-ready setup.

In particular:

- certificates may be self-signed in the lab environment;
- resources are sized for a demo environment;
- the dashboard is a static presentation interface;
- real secrets are not included in the repository;
- infrastructure settings may need adjustment before production use.

---

## Technologies

### CI/CD & SCM

`GitLab CE` · `GitLab CI/CD` · `GitLab Runner` · `GitLab Container Registry`

### DevSecOps

`SAST` · `Semgrep` · `Secret Detection` · `Container Scanning` · `OWASP ZAP` · `DAST` · `DefectDojo`

### Containers & Orchestration

`Docker` · `Docker Compose` · `Kubernetes` · `K3s`

### GitOps

`FluxCD` · `Kustomize`

### Application

`Spring Boot`

---

## Project Objective

The main goal is to implement a complete DevSecOps chain that:

- automates the CI/CD cycle;
- embeds security into the pipeline;
- centralizes security findings;
- uses Git as the source of truth;
- automates Kubernetes deployments;
- isolates multiple environments;
- implements a reproducible self-hosted architecture.

---

## Author

**Hajar Zouhair**

Final-year engineering project – Network, Systems and Programmable Services Engineering
