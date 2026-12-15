# Mcommerce DevOps

Spring Boot microservices application (`clientui`, `microservice-produits`, `microservice-commandes`, `microservice-paiement`) used for the DevOps project.

## Pre-commit hooks

The repository uses [pre-commit](https://pre-commit.com) to run checks before each commit. Install it once per clone:

```bash
pip install pre-commit
pre-commit install
```

From then on every `git commit` runs the hooks in [`.pre-commit-config.yaml`](.pre-commit-config.yaml):

| Hook | What it blocks |
|---|---|
| gitleaks | Secrets such as tokens and passwords in the staged changes |
| detect-private-key | Private key files |
| check-added-large-files | Files larger than 500 KB |
| check-yaml, check-xml | Broken YAML (Kubernetes, workflows) and XML (`pom.xml`) |
| check-merge-conflict | Leftover merge conflict markers |
| trailing-whitespace | Trailing spaces |
| hadolint | Dockerfile problems (runs once Dockerfiles exist) |

Run every hook on the whole repository without committing:

```bash
pre-commit run --all-files
```

The hooks need Go installed for the first run, because the gitleaks hook is built from source.

### Skipping the hooks does not help

`git commit --no-verify` skips the hooks locally, but the workflow [`.github/workflows/pre-commit.yml`](.github/workflows/pre-commit.yml) runs the same checks on every push and pull request. It also scans the whole commit history with gitleaks, because the gitleaks hook only looks at staged changes.

If a secret was committed, treat it as leaked: revoke and rotate it first, then remove it from the history.
