# PFE – DevSecOps CI/CD & GitOps

> Mise en place d’une chaîne DevSecOps CI/CD automatisée et centralisée avec GitLab CE, Kubernetes/K3s, FluxCD et DefectDojo.

Projet de fin d’études réalisé autour d’une infrastructure **self-hosted**, permettant d’automatiser le cycle de développement, d’intégrer la sécurité au pipeline CI/CD et de déployer une application Spring Boot sur plusieurs environnements Kubernetes selon une approche **GitOps**.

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

### Principes d’architecture

- **GitLab CE** centralise le code source, la CI/CD et le Container Registry.
- **GitLab Runner** exécute les jobs CI/CD.
- **GitLab CI/CD** automatise le build, les contrôles qualité et les scans de sécurité.
- **DefectDojo** centralise les résultats des différents outils de sécurité.
- **FluxCD** assure le déploiement continu selon le principe GitOps.
- **K3s/Kubernetes** héberge l’application sur quatre environnements.
- Le déploiement est **pull-based** : FluxCD récupère l’état désiré depuis Git et le réconcilie avec le cluster.
- **Git constitue la source de vérité** pour l’état désiré de l’application et de sa configuration de déploiement.

---

## CI/CD & DevSecOps Pipeline

Le pipeline intègre les contrôles de sécurité directement dans le cycle CI/CD :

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

### Contrôles de sécurité

| Contrôle | Objectif |
|---|---|
| SAST / Semgrep | Détection de vulnérabilités dans le code source |
| Secret Detection | Détection de secrets ou credentials exposés |
| Container Scanning | Analyse des vulnérabilités des images Docker |
| DAST / OWASP ZAP | Tests de sécurité sur l’application déployée |
| DefectDojo | Centralisation et suivi des résultats de sécurité |
| TLS / HTTPS | Sécurisation des communications |
| GitLab Protected / Masked Variables | Gestion sécurisée des variables sensibles |
| SSH deploy key | Authentification sécurisée pour les opérations GitOps |

La sécurité est ainsi intégrée au cycle de développement et au pipeline plutôt que traitée uniquement après le déploiement.

---

## GitOps

Le projet sépare clairement la **CI** du **déploiement**.

### CI — GitLab CI/CD

GitLab CI/CD est responsable de :

- construire l’application ;
- construire et publier l’image Docker ;
- exécuter les contrôles qualité ;
- exécuter les scans de sécurité ;
- produire les rapports ;
- mettre à jour l’état souhaité dans le dépôt GitOps.

### CD — FluxCD

FluxCD est responsable du déploiement :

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

FluxCD surveille le dépôt GitOps et réconcilie automatiquement l’état du cluster avec l’état déclaré dans Git.

Cette approche permet de conserver **Git comme source de vérité** et d’utiliser un modèle de déploiement **pull-based**.

---

## Environnements Kubernetes

L’application est organisée en quatre environnements :

| Environnement | Namespace | Replicas | Objectif |
|---|---|---:|---|
| Development | `dev` | 1 | Développement |
| Testing | `test` | 1 | Tests et validation |
| Pre-production | `preprod` | 2 | Validation proche de la production |
| Production | `prod` | 2 | Déploiement final |

Chaque environnement possède ses propres manifests Kubernetes et peut être géré indépendamment via GitOps.

---

## Structure du dépôt

```text
.
├── README.md
├── .gitignore
├── .env.example
├── .gitlab-ci.yml
├── docker-compose.yaml
│
├── defectdojo/                 # Git submodule – DefectDojo officiel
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

### Principaux fichiers et répertoires

- `.gitlab-ci.yml` : pipeline CI/CD et contrôles de sécurité.
- `docker-compose.yaml` : infrastructure self-hosted GitLab / Runner / DefectDojo.
- `.env.example` : modèle de configuration sans secrets.
- `kubernetes/` : manifests Kubernetes organisés par environnement.
- `gitops-dashboard/` : interface statique de présentation de l’architecture GitOps.
- `docs/` : documentation et diagrammes d’architecture.
- `defectdojo/` : sous-module pointant vers le dépôt officiel DefectDojo.

---

## Sécurité et gestion des secrets

Aucun secret réel n’est versionné dans ce dépôt.

Les éléments sensibles sont volontairement exclus de Git :

- mots de passe ;
- clés privées SSH ;
- certificats privés ;
- tokens API ;
- credentials du Container Registry ;
- variables d’environnement sensibles ;
- données persistantes de GitLab ;
- configuration locale du Runner.

Les secrets sont injectés via :

- `.env` local non versionné ;
- variables CI/CD GitLab **Protected** et **Masked** ;
- clés SSH utilisées via les mécanismes sécurisés du pipeline.

Le fichier `.env.example` fournit uniquement les noms et valeurs d’exemple nécessaires à la configuration.

---

## DefectDojo

DefectDojo est intégré au projet comme **Git submodule** afin de conserver le code officiel du projet séparé du code spécifique au PFE.

Le dépôt officiel est utilisé comme source de l’installation Docker de DefectDojo.

### Initialiser le submodule

Pour cloner le projet avec DefectDojo :

```bash
git clone --recurse-submodules <REPOSITORY_URL>
cd <PROJECT_DIRECTORY>
```

Si le projet a déjà été cloné sans les sous-modules :

```bash
git submodule update --init --recursive
```

Le répertoire obtenu est alors :

```text
defectdojo/
├── Dockerfile.django-debian
├── Dockerfile.nginx-debian
├── docker/
├── dojo/
├── nginx/
└── ...
```

Le `docker-compose.yaml` principal peut ainsi référencer les Dockerfiles officiels présents dans `./defectdojo`.

> Le code source de DefectDojo n’est pas réécrit ou dupliqué dans ce projet : il est référencé via un submodule afin de conserver une séparation claire entre la dépendance externe et les configurations spécifiques au PFE.

---

## Installation

### 1. Cloner le projet

```bash
git clone --recurse-submodules <REPOSITORY_URL>
cd <PROJECT_DIRECTORY>
```

### 2. Configurer l’environnement

```bash
cp .env.example .env
```

Puis renseigner les valeurs correspondant à l’environnement local.

### 3. Démarrer l’infrastructure

```bash
docker compose up -d
```

### 4. Configurer GitLab Runner

Enregistrer le Runner auprès de l’instance GitLab :

```bash
gitlab-runner register
```

Puis configurer les variables CI/CD protégées et masquées nécessaires au pipeline.

### 5. Déploiement

Une fois le pipeline exécuté :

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

Le fichier :

```text
gitops-dashboard/flux_gitops_ui.html
```

est une **interface statique de démonstration et de présentation** de l’architecture GitOps.

Il présente notamment :

- les quatre environnements ;
- les composants FluxCD ;
- le flux GitLab CI → GitOps → FluxCD → Kubernetes ;
- les principaux contrôles DevSecOps ;
- les commandes utiles pour vérifier FluxCD ;
- la structure du dépôt.

> Le dashboard n’interroge pas directement l’API Kubernetes et ne fournit donc pas un état temps réel du cluster. Les statuts affichés représentent les environnements configurés dans l’architecture.

Pour obtenir l’état réel du cluster, utiliser notamment :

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

## Limitations et contexte

Ce projet a été réalisé dans un environnement de laboratoire / PFE.

Certaines configurations sont adaptées à une infrastructure self-hosted de démonstration et ne constituent pas nécessairement une configuration production-ready.

En particulier :

- les certificats peuvent être auto-signés dans l’environnement de laboratoire ;
- les ressources sont dimensionnées pour un environnement de démonstration ;
- le dashboard est une interface de présentation statique ;
- les secrets réels ne sont pas inclus dans le dépôt ;
- les paramètres d’infrastructure peuvent nécessiter une adaptation avant une utilisation en production.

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

L’objectif principal est de mettre en œuvre une chaîne DevSecOps complète permettant de :

- automatiser le cycle CI/CD ;
- intégrer la sécurité au pipeline ;
- centraliser les résultats de sécurité ;
- utiliser Git comme source de vérité ;
- automatiser les déploiements Kubernetes ;
- isoler plusieurs environnements ;
- mettre en œuvre une architecture self-hosted reproductible.

---

## Author

**Hajar Zouhair**

Projet de fin d’études – Ingénierie Réseaux, Systèmes et Services Programmables
