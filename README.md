# devops-tp-atlas

Application Flask de gestion de tâches réalisée dans le cadre du TP DevOps.

## Équipe et rôles

| Rôle | Surnom | Responsabilité |
| --- | --- | --- |
| Étudiant A | Le Capitaine | Application Flask, tests, dépôt Git et release |
| Étudiant B | Le Maître des Conteneurs | Docker, Docker Compose, Prometheus et publication GHCR |
| Étudiant C | Le Gardien du Pipeline | Intégration continue, qualité et sécurité |
| Étudiant D | L'Architecte du Cloud | Infrastructure as Code (Terraform) et déploiement |

## Commandes Python (local)

```bash
python -m venv .venv
source .venv/Scripts/activate   # Git Bash sous Windows
pip install -r requirements.txt -r requirements-dev.txt
pytest --cov=app --cov-fail-under=70
ruff check .
bandit -r app.py
pip-audit -r requirements.txt
python app.py
```

## Pipeline CI/CD

![CI](https://github.com/AliMK350/devops-tp-atlas/actions/workflows/ci.yml/badge.svg)

### Schéma du pipeline

```mermaid
flowchart LR
    A["Push / PR"] --> B["quality (ruff, pytest, bandit, pip-audit)"]
    A --> C["security (Gitleaks, Trivy fs)"]
    B --> D["docker (build, scan Trivy, GHCR)"]
    C --> D
    D --> E["terraform / deploy (D)"]
```

### Rôle de chaque job

| Job | Responsable | Ce qu'il fait |
| --- | --- | --- |
| `quality` | Étudiant C | Vérifie le style/lint (`ruff`), les tests et la couverture ≥ 70 % (`pytest --cov`), les failles de code Python (`bandit`) et les dépendances vulnérables (`pip-audit`). |
| `security` | Étudiant C | Détecte les secrets dans tout l'historique Git (`Gitleaks`, `fetch-depth: 0`) et les vulnérabilités `HIGH`/`CRITICAL` dans le dépôt (`Trivy fs`). |
| `docker` | Étudiant B | Construit l'image Docker, la scanne avec `Trivy`, puis la publie sur GHCR (étiquetée avec le SHA du commit et `latest`) sur push vers `main`. |
| `terraform` / `deploy` | Étudiant D | Valide l'infrastructure Terraform et déploie l'image publiée. |

### Contrôles complémentaires

- **`pre-commit`** (`.pre-commit-config.yaml`) : exécute `ruff` et `gitleaks` en local **avant** chaque commit.
- **`Dependabot`** (`.github/dependabot.yml`) : vérifie chaque semaine les mises à jour `pip` et `github-actions` et ouvre des PR vers `develop`.

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```
## Commandes Docker

```bash
# Construire et lancer l'application avec Prometheus
docker compose up --build -d
docker compose ps
docker compose down

# Lancer l'image publiée
docker pull ghcr.io/alimk350/devops-tp-atlas:latest
docker run --rm -p 5000:5000 ghcr.io/alimk350/devops-tp-atlas:latest
```
