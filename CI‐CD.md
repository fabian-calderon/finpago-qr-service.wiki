# CI/CD Pipeline

## Workflow

Trigger: Pull Request hacia main

Steps:

1. Install dependencies
2. Run pytest
3. Run linter
4. Run Bandit
5. Publish result

## Falla automática si:

- Coverage < mínimo
- Vulnerabilidad High detectada
- Tests fallan
