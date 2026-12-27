# DevOps TP – Équipe 1

![CI Pipeline](https://github.com/haanae5/devops-tp-equipe1/actions/workflows/ci.yml/badge.svg?branch=develop)

## 1. Présentation du projet

Ce projet consiste à mettre en place une chaîne DevOps complète pour une application Python Flask de gestion des tâches.

Il intègre le développement collaboratif, les tests automatisés, la sécurité, la conteneurisation, l'infrastructure as Code et la supervision.

## 2. Membres de l'équipe

| Étudiant | GitHub | Rôle |
|---|---|---|
| A | haanae5 | Capitaine, développement et coordination |
| B | Marwane-cyber | Docker et conteneurisation |
| C | hibatouun | CI/CD et sécurité |
| D | Rabie-dev621 | Terraform et déploiement |

## 3. Technologies utilisées

- Python et Flask
- Git et GitHub
- GitHub Actions
- Docker et Docker Compose
- Terraform
- Prometheus
- Ruff et Pytest
- Bandit, pip-audit, Gitleaks et Trivy
- GitHub Container Registry (GHCR)

## 4. Installation du projet

```bash
git clone https://github.com/haanae5/devops-tp-equipe1.git
cd devops-tp-equipe1
```

Création de l'environnement virtuel sous Windows :

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Installation des dépendances :

```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

Lancement de l'application :

```bash
python app.py
```

## 5. Endpoints de l'application

| Méthode | Endpoint | Description |
|---|---|---|
| GET | /health | Vérification de l'état du service |
| GET | /tasks | Liste des tâches |
| POST | /tasks | Création d'une tâche |
| PUT | /tasks/{id}/done | Marquer une tâche comme terminée |
| GET | /metrics | Métriques Prometheus |
| GET | /about | Informations et version de l'application |

## 6. Tests et qualité du code

```bash
ruff check .
pytest --cov=app --cov-fail-under=70
```

Résultats obtenus lors des tests locaux :

- 6 tests unitaires réussis.
- Couverture du code : 97 %.
- Seuil minimum exigé : 70 %.

## 7. Sécurité

```bash
bandit -r app.py
pip-audit -r requirements.txt
```

| Outil | Fonction |
|---|---|
| Bandit | Analyse de sécurité du code Python |
| pip-audit | Détection des dépendances vulnérables |
| Gitleaks | Détection des secrets exposés |
| Trivy | Analyse des vulnérabilités du projet et des images Docker |

## 8. Pipeline CI/CD

La pipeline GitHub Actions automatise les contrôles de qualité, les tests, les analyses de sécurité, la construction de l'image Docker et la validation Terraform.

```mermaid
flowchart TD
    A[Push ou Pull Request] --> B[GitHub Actions]
    B --> C[Code Quality and Tests]
    B --> D[Security Scanning]
    C --> E[Docker Build et Scan]
    D --> E
    B --> F[Validation Terraform]
    E --> G[Publication GHCR sur main]
```

La pipeline comprend quatre jobs principaux :

- Quality : Ruff, Pytest, Bandit et pip-audit.
- Security : Gitleaks et Trivy.
- Docker : construction, analyse et publication de l'image.
- Terraform : formatage, initialisation et validation de l'infrastructure.

## 9. Conteneurisation

Construction de l'image Docker :

```bash
docker build -t tp-devops .
```

Démarrage des services :

```bash
docker compose up -d
```

Vérification des services :

```bash
docker compose ps
```

Arrêt des services :

```bash
docker compose down
```

## 10. Infrastructure as Code

L'infrastructure est gérée avec Terraform.

```bash
cd infra
terraform fmt -check -recursive
terraform init
terraform validate
```

## 11. Supervision

Prometheus permet de collecter les métriques de l'application Flask à travers l'endpoint `/metrics` et de surveiller la disponibilité du service.

## 12. Organisation Git

- `main` : branche principale.
- `develop` : branche d'intégration.
- `feature/*` : nouvelles fonctionnalités.
- `fix/*` : corrections.

Les modifications sont intégrées à travers des Pull Requests, des revues de code et des vérifications automatisées.

## 13. Version et déploiement

Version prévue : **v1.0.0**.

Le déploiement automatique est en cours de finalisation.

## 14. Conclusion

Ce projet permet de mettre en pratique les principes DevOps à travers l'automatisation, la collaboration, la sécurité, la conteneurisation et la supervision d'une application Python Flask.

## Infrastructure as Code – Terraform

### Présentation

L'infrastructure de notre application Flask est gérée avec Terraform et le provider Docker.

Terraform permet de créer et gérer automatiquement les ressources nécessaires au déploiement de l'application.

### Structure des fichiers

- `infra/main.tf` : définition des ressources Docker.
- `infra/variables.tf` : configuration des variables.
- `infra/outputs.tf` : affichage de l'URL de l'application.
- `.gitignore` : exclusion des fichiers Terraform locaux.

### Commandes Terraform

Initialisation :

`terraform init`

Formatage :

`terraform fmt`

Validation :

`terraform validate`

Prévisualisation :

`terraform plan -var="image=ghcr.io/haanae5/devops-tp-equipe1:latest"`

Déploiement :

`terraform apply -var="image=ghcr.io/haanae5/devops-tp-equipe1:latest"`

Suppression :

`terraform destroy -var="image=ghcr.io/haanae5/devops-tp-equipe1:latest"`

### Gestion des environnements

Deux environnements sont configurés avec Terraform Workspaces :

- Staging : port 8080.
- Production : port 8081.

### Déploiement continu

Le workflow GitHub Actions comprend un job Terraform pour vérifier l'infrastructure et un job Deploy pour automatiser le déploiement et vérifier la disponibilité de l'application avec `/health`.

### Difficultés rencontrées

Les principales difficultés concernent la configuration du provider Docker sous Windows, la gestion des variables Terraform, la connexion avec Docker et la gestion des environnements à travers les Workspaces.

### Conclusion

Terraform permet d'automatiser la création, la configuration et la suppression de l'infrastructure Docker, tout en facilitant la reproductibilité des environnements.