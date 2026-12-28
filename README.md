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
