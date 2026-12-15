# Retail Store Sample App (`retail-store-sample-app`)

Application monorepo and **supply-chain hardened GitHub Actions CI pipelines** for the **[Retail Store DevSecOps](https://github.com/retail-store-devsecops)** organization.

![Java 21](https://img.shields.io/badge/Java-21_Spring_Boot-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/Go-Gin-00ADD8?style=flat-square&logo=go&logoColor=white)
![Node.js 20](https://img.shields.io/badge/Node.js-20_NestJS-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-SHA--Pinned-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![SonarCloud](https://img.shields.io/badge/SonarCloud-SAST_%26_Coverage-F3702A?style=flat-square&logo=sonarcloud&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-2--Pass_Gate-1904DA?style=flat-square&logo=aquasecurity&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Multi--Stage_Non--Root-2496ED?style=flat-square&logo=docker&logoColor=white)

Part of the three-repository DevSecOps platform:

1. **[`retail-store-sample-app`](https://github.com/retail-store-devsecops/retail-store-sample-app)** _(this repo)_ — Microservices source code, Dockerfiles, tests, and CI pipelines (build, SAST, Trivy gates, registry push, and immutable `@sha256` GitOps promotion).
2. **[`retail-store-infra`](https://github.com/retail-store-devsecops/retail-store-infra)** — Terraform IaC (3-tier VPC, EKS `1.36`, RDS MySQL/PostgreSQL, ECR, IAM OIDC/IRSA).
3. **[`retail-store-gitops`](https://github.com/retail-store-devsecops/retail-store-gitops)** — Helm charts, ArgoCD App-of-Apps, External Secrets Operator, Tailscale zero-trust ingress, and Prometheus/Grafana observability.

---

## CI/CD Pipeline Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/retail-store-devsecops/.github/main/assets/devsecops-cicd-flow.png" alt="Retail Store DevSecOps CI/CD and GitOps Delivery Pipeline" width="100%" />
</p>

---

## Microservices & Operational Contracts

| Service        | Path           | Stack / Build                | Coverage Report                 | Runtime Image (`Dockerfile`)                                | Port   | Readiness Probe              | Metrics Path           | SonarCloud Project Key  |
| :------------- | :------------- | :--------------------------- | :------------------------------ | :---------------------------------------------------------- | :----- | :--------------------------- | :--------------------- | :---------------------- |
| **`ui`**       | `src/ui`       | Java 21 / Maven              | `target/site/jacoco/jacoco.xml` | `amazonlinux:2023`, `USER appuser`                          | `8080` | `/actuator/health/readiness` | `/actuator/prometheus` | `retail-store-ui`       |
| **`cart`**     | `src/cart`     | Java 21 / Maven              | `target/site/jacoco/jacoco.xml` | `amazonlinux:2023`, `USER appuser`                          | `8080` | `/actuator/health/readiness` | `/actuator/prometheus` | `retail-store-cart`     |
| **`orders`**   | `src/orders`   | Java 21 / Maven              | `target/site/jacoco/jacoco.xml` | `amazonlinux:2023`, `USER appuser`                          | `8080` | `/actuator/health/readiness` | `/actuator/prometheus` | `retail-store-orders`   |
| **`catalog`**  | `src/catalog`  | Go / Gin                     | `coverage.out`                  | `amazonlinux:2023`, `USER appuser`                          | `8080` | `/health`                    | `/metrics`             | `retail-store-catalog`  |
| **`checkout`** | `src/checkout` | Node.js 20 / Yarn 4 / NestJS | `coverage/lcov.info`            | `node:20-alpine` build → `amazonlinux:2023`, `USER appuser` | `8080` | `/health`                    | `/metrics`             | `retail-store-checkout` |

Supporting directories:

- `src/app` — Local Docker Compose stack
- `src/e2e` — End-to-end tests (`scripts/e2e*.sh`)
- `src/load-generator` — Artillery traffic generator
- `src/misc/style/java` — Shared Java Checkstyle rules
- `src/recommendations/openapi.yml` — OpenAPI contract used by `ui`

> **Runtime Note for `catalog`:** `catalog` uses `sethvargo/go-envconfig` to load environment variables (`RETAIL_CATALOG_PERSISTENCE_USER`, `RETAIL_CATALOG_PERSISTENCE_PASSWORD`). Because `go-envconfig` expands `$VAR` syntax inside values, database passwords containing `$` will fail authentication—use an alphanumeric password (or dedicated app user) when provisioning credentials.

---

## GitHub Actions Workflows (`.github/workflows/`)

All third-party actions are **pinned to full 40-character commit SHAs** with explicit least-privilege `permissions:` blocks (`contents: read`, `packages: write`, `id-token: write`, `security-events: write`).

| Workflow                           | Role                                                                                                                                                                                                                                                                                                                                     |
| :--------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`ci.yml`**                       | Orchestrator triggered on `push`/`pull_request` to `main` and manual `workflow_dispatch` (`target_service`: `all`, `ui`, `catalog`, `cart`, `checkout`, `orders`). Runs `Stage 0` path filtering (`dorny/paths-filter`), fans out matrix jobs, and runs `Stage 5b` GitOps promotion.                                                     |
| **`_service-test-sonar.yml`**      | Reusable **Stages 1–2**: language-native linting, unit tests, coverage generation (`Checkstyle`/`JaCoCo`, `gofmt`/`go vet`/`go test`, Yarn/Jest), and **SonarCloud** analysis with `-Dsonar.qualitygate.wait=true`. Skips SonarCloud cleanly with a warning if `SONAR_TOKEN` is unset.                                                   |
| **`_service-build-scan-push.yml`** | Reusable **Stages 3–5a**: warms Maven `~/.m2` cache for Java services, runs **Trivy FS** 2-pass scan, builds multi-stage Docker image with BuildKit GHA layer caching, runs **Trivy Image** 2-pass scan pre-push, and pushes immutable images to **GHCR** (and **Amazon ECR** when `vars.AWS_APP_ECR_ROLE_ARN` is set via keyless OIDC). |

### Immutable GitOps Promotion (`Stage 5b`)

On pushes/dispatches to `main` (never on PRs), `update-gitops` runs under `concurrency: gitops-dev-promotion` to avoid matrix race conditions, downloads `image-meta-*` artifacts, checks out `retail-store-devsecops/retail-store-gitops`, and uses `yq` to write the exact:

- `image.repository`
- `image.tag` (`sha-<short-sha>`)
- `image.digest` (`sha256:...`)

into `environments/dev/<service>-values.yaml` and commits back to `main`.

---

## Trivy Security Policy & `.trivyignore.yaml`

Both filesystem (`trivy fs`) and container image (`trivy image`) scans execute in **two passes**:

| Pass                    | Severities                          | Unfixed CVEs                       | Exit Code | Action                                                                                                      |
| :---------------------- | :---------------------------------- | :--------------------------------- | :-------- | :---------------------------------------------------------------------------------------------------------- |
| **Pass 1 (Visibility)** | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` | Included (`ignore-unfixed: false`) | `"0"`     | Exports SARIF and uploads to **GitHub Code Scanning** for full audit visibility                             |
| **Pass 2 (Hard Gate)**  | `HIGH`, `CRITICAL` + secrets        | Ignored (`ignore-unfixed: true`)   | `"1"`     | **Blocks the build** before pushing to GHCR/ECR if any fixable High/Critical CVE or hardcoded secret exists |

### Documented Risk Acceptances ([`.trivyignore.yaml`](.trivyignore.yaml))

Pass 2 applies 3 time-boxed exceptions (Pass 1 still tracks them in GitHub Security):

- `CVE-2026-47884` (`expired_at: 2027-03-01`) — `XsltView` unused; requires Spring Boot 3 → 4 major upgrade.
- `CVE-2026-47890` (`expired_at: 2027-03-01`) — SSE view rendering unused; requires Spring Boot 3 → 4 major upgrade.
- `CVE-2026-47892` (`expired_at: 2027-03-01`) — WebFlux functional endpoints unused; requires Spring Boot 3 → 4 major upgrade.

---

## Required GitHub Secrets & Variables

| Name                   | Type     | Required   | Purpose                                                                               |
| :--------------------- | :------- | :--------- | :------------------------------------------------------------------------------------ |
| `SONAR_TOKEN`          | Secret   | Optional   | Enables SonarCloud SAST & Quality Gate in Stages 1–2                                  |
| `GITOPS_SSH_KEY`       | Secret   | Optional\* | SSH deploy key with write access to `retail-store-gitops` (preferred)                 |
| `GITOPS_TOKEN`         | Secret   | Optional\* | Fallback PAT if `GITOPS_SSH_KEY` is not set                                           |
| `AWS_APP_ECR_ROLE_ARN` | Variable | Optional   | IAM Role ARN for keyless OIDC push to Amazon ECR (falls back to GHCR only when empty) |
| `AWS_REGION`           | Variable | Optional   | Defaults to `eu-west-1`                                                               |

<sub>\*If neither `GITOPS_SSH_KEY` nor `GITOPS_TOKEN` is set, Stage 5b logs a warning and skips automatic GitOps promotion.</sub>

---

## Local Development

```bash
# Start full local stack via Docker Compose
DB_PASSWORD=secret docker compose --project-directory src/app up --build

# Or use Yarn scripts (Yarn 4.11.0 + Nx + Lefthook)
yarn compose:up
yarn compose:down
```

Then open `http://localhost:8888`. See [`DEVELOPER_GUIDE.md`](DEVELOPER_GUIDE.md) for additional workspace details.

---

## Repository Layout

```text
.
├── .github/workflows/
│   ├── ci.yml                         # Main orchestrator (path filter, matrix, GitOps promotion)
│   ├── _service-test-sonar.yml        # Reusable lint, unit tests, coverage & SonarCloud
│   └── _service-build-scan-push.yml   # Reusable Trivy 2-pass gates, Docker build & ECR/GHCR push
├── .trivyignore.yaml                  # Time-boxed Pass 2 vulnerability exceptions
├── scripts/                           # E2E helper scripts (compose, kind)
└── src/
    ├── app/                           # Docker Compose local stack
    ├── cart/                          # Java 21 / Spring Boot + sonar-project.properties
    ├── catalog/                       # Go / Gin + sonar-project.properties
    ├── checkout/                      # Node.js 20 / NestJS + sonar-project.properties
    ├── orders/                        # Java 21 / Spring Boot + sonar-project.properties
    ├── ui/                            # Java 21 / Spring Boot + sonar-project.properties
    ├── e2e/                           # End-to-end test suite
    ├── load-generator/                # Artillery traffic generator
    ├── misc/                          # Shared style configs (Checkstyle)
    └── recommendations/               # OpenAPI spec
```

## Credits

Base microservices adapted from [aws-containers/retail-store-sample-app](https://github.com/aws-containers/retail-store-sample-app) (see [`LICENSE`](LICENSE)).
