# Retail Store Sample App (Application Monorepo)

Application source code and CI pipelines for the **Retail Store DevSecOps** organization (`retail-store-devsecops`).

## Organization Architecture

This project is split across three repositories following GitOps and DevSecOps best practices:

1. **[`retail-store-sample-app`](https://github.com/retail-store-devsecops/retail-store-sample-app)** _(this repo)_ — Microservices source code, unit/E2E tests, load generator, and **GitHub Actions CI** (SonarQube SAST, Trivy FS & image scans, Docker build & push).
2. **[`retail-store-infra`](https://github.com/retail-store-devsecops/retail-store-infra)** — **Terraform** Infrastructure-as-Code (VPC, Amazon EKS, ECR, IAM/OIDC) scanned with Trivy IaC.
3. **[`retail-store-gitops`](https://github.com/retail-store-devsecops/retail-store-gitops)** — **ArgoCD** GitOps manifests, microservice Helm charts, Ingress, and observability stack (**Prometheus & Grafana**).

## Microservices (`src/`)

| Service      | Path           | Language / Framework          | Default Backing Store                   |
| :----------- | :------------- | :---------------------------- | :-------------------------------------- |
| **UI**       | `src/ui`       | Java (Spring Boot)            | Stateless BFF / Storefront              |
| **Catalog**  | `src/catalog`  | Go (Gin)                      | MySQL / MariaDB (+ optional OpenSearch) |
| **Cart**     | `src/cart`     | Java (Spring Boot)            | DynamoDB                                |
| **Checkout** | `src/checkout` | Node.js / TypeScript (NestJS) | Redis                                   |
| **Orders**   | `src/orders`   | Java (Spring Boot)            | PostgreSQL + RabbitMQ                   |

Supporting tools:

- `src/e2e` — End-to-end tests
- `src/load-generator` — Artillery traffic generator
- `src/app` — Local Docker Compose stack

## Local Development (Docker Compose)

```bash
DB_PASSWORD=secret docker compose --project-directory src/app up --build
```

Then open `http://localhost:8888`.
