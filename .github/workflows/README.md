# eShop GitHub Actions Workflows

Complete CI/CD pipeline for the eShop microservices application, including build, test, package, publish, and deployment workflows.

## Overview

This repository uses a combination of **reusable workflows** (centralized in `../reusable-workflows/`) and **main workflows** (in this directory) to create a comprehensive, maintainable CI/CD pipeline.

## Workflow Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Pull Request / Push                       │
└────────────┬────────────────────────────────┬───────────────┘
             │                                 │
             ▼                                 ▼
    ┌────────────────┐                ┌────────────────┐
    │ ci-build-test  │                │ ci-code-quality│
    │  (All Tests)   │                │  (Quality Gate)│
    └────────┬───────┘                └────────────────┘
             │
             ├─→ Libraries
             ├─→ Services (Unit + Functional)
             ├─→ MAUI Apps
             └─→ E2E (Playwright)

┌─────────────────────────────────────────────────────────────┐
│                    Push to main                              │
└────────────┬────────────────────────────────┬───────────────┘
             │                                 │
             ▼                                 ▼
    ┌────────────────┐                ┌────────────────┐
    │ package-       │                │ deploy-dev     │
    │ services       │                │ (Auto Deploy)  │
    └────────────────┘                └────────────────┘
             │
             └─→ 9 service containers → ghcr.io

┌─────────────────────────────────────────────────────────────┐
│                    Tag: v*.*.* (Version)                     │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
    ┌────────────────┐
    │ package-       │ + ┌────────────────┐
    │ services       │   │ deploy-staging │
    └────────────────┘   └────────────────┘
                                  │
                                  └─→ Integration Tests

┌─────────────────────────────────────────────────────────────┐
│              Tag: lib-v*.*.* (Library Version)               │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
    ┌────────────────┐
    │ publish-       │
    │ libraries      │ → GitHub Packages (NuGet)
    └────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    Manual Trigger (Production)               │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
    ┌────────────────┐
    │ deploy-prod    │
    │ + Approval Gate│
    │ + Backup       │
    │ + Smoke Tests  │
    └────────────────┘
```

## Workflows

### CI/CD Main Workflows

| Workflow | Trigger | Purpose | Status Required |
|----------|---------|---------|----------------|
| **ci-build-test.yml** | PR, Push to main | Build and test all services, libraries, and apps | ✅ Required |
| **ci-code-quality.yml** | PR | Code coverage, linting, security scanning | ⚠️ Recommended |
| **package-services.yml** | Push to main, Tags | Build Docker images for all services | - |
| **publish-libraries.yml** | Tag: lib-v*.*.* | Publish NuGet packages | - |
| **deploy-dev.yml** | Push to main | Auto-deploy to dev environment | - |
| **deploy-staging.yml** | Tag: v*.*.* | Deploy to staging with tests | - |
| **deploy-prod.yml** | Manual only | Production deployment with approval | 🔒 Protected |

### Reusable Workflows (in ../reusable-workflows/)

| Workflow | Purpose |
|----------|---------|
| **dotnet-build-test.yml** | Build and test .NET projects with coverage |
| **dotnet-publish-nuget.yml** | Package and publish NuGet packages |
| **dotnet-build-push-container.yml** | Build and push Docker images |
| **k8s-deploy.yml** | Deploy to Kubernetes/AKS |

## Workflow Details

### 1. CI Build & Test (`ci-build-test.yml`)

**Triggers:**
- Pull requests to `main`
- Push to `main`
- Manual dispatch

**What it does:**
1. Tests all shared libraries (EventBus, ServiceDefaults, etc.)
2. Tests all API services with unit and functional tests
3. Builds MAUI applications (Windows runner)
4. Runs Playwright E2E tests
5. Generates test summary and coverage reports

**Parallel execution:** Libraries → Services (parallel) → E2E

### 2. Code Quality (`ci-code-quality.yml`)

**Triggers:**
- Pull requests to `main`

**Quality gates:**
- Code coverage (70% threshold)
- Dependency vulnerability scanning
- Code formatting (dotnet format)
- Markdown linting
- Build performance monitoring

### 3. Package Services (`package-services.yml`)

**Triggers:**
- Push to `main` (tags as `latest`)
- Tag push `v*.*.*` (tags as version)
- Manual dispatch

**Services packaged:**
- basket-api
- catalog-api
- ordering-api
- identity-api
- webhooks-api
- payment-processor
- order-processor
- webapp
- webhook-client

**Output:** Docker images pushed to `ghcr.io`

### 4. Publish Libraries (`publish-libraries.yml`)

**Triggers:**
- Tag push `lib-v*.*.*`
- Manual dispatch

**Libraries published:**
- eShop.EventBus
- eShop.EventBusRabbitMQ
- eShop.IntegrationEventLogEF
- eShop.ServiceDefaults
- eShop.WebAppComponents
- eShop.Ordering.Domain
- eShop.Ordering.Infrastructure

**Output:** NuGet packages to GitHub Packages

### 5. Deploy to Development (`deploy-dev.yml`)

**Triggers:**
- Push to `main` (auto-deploy)
- Manual dispatch

**Deployment order:**
1. Infrastructure (PostgreSQL, RabbitMQ, Redis)
2. Identity API (authentication)
3. All APIs (parallel)
4. Background workers
5. WebApp (frontend)
6. Smoke tests

**Environment:** `eshop-dev` namespace in AKS

### 6. Deploy to Staging (`deploy-staging.yml`)

**Triggers:**
- Tag push `v*.*.*`
- Manual dispatch

**Additional features:**
- Health checks enabled
- Integration tests after deployment
- Larger resource allocations

**Environment:** `eshop-staging` namespace in AKS

### 7. Deploy to Production (`deploy-prod.yml`)

**Triggers:**
- Manual dispatch only

**Safety features:**
- ✅ Image tag validation (no `latest` allowed)
- ✅ Manual approval gate (GitHub environment protection)
- ✅ Pre-deployment backup
- ✅ Production-grade infrastructure config (HA, replicas)
- ✅ Sequential deployment with health checks
- ✅ Automatic rollback on failure
- ✅ Comprehensive smoke tests
- ✅ Deployment audit trail

**Environment:** `eshop-prod` namespace in AKS

## Usage

### Running Tests on PR

Tests run automatically on every PR:
```bash
git checkout -b feature/my-feature
git push origin feature/my-feature
# Create PR → workflows run automatically
```

### Deploying to Development

Push to main:
```bash
git checkout main
git pull
git merge feature/my-feature
git push origin main
# → Triggers: ci-build-test, package-services, deploy-dev
```

### Deploying to Staging

Create a version tag:
```bash
git tag v1.2.3
git push origin v1.2.3
# → Triggers: package-services, deploy-staging
```

### Publishing Libraries

Create a library version tag:
```bash
git tag lib-v1.0.5
git push origin lib-v1.0.5
# → Triggers: publish-libraries
```

### Deploying to Production

1. Go to **Actions** tab
2. Select **Deploy to Production**
3. Click **Run workflow**
4. Enter the image tag (e.g., `v1.2.3`)
5. Select deployment strategy
6. Click **Run workflow**
7. Wait for approval (environment protection rules)
8. Monitor deployment progress

## Required Secrets

Configure these secrets in GitHub repository settings:

### Azure/AKS Authentication (OIDC)
- `AZURE_CLIENT_ID` - Azure AD App Client ID
- `AZURE_TENANT_ID` - Azure AD Tenant ID
- `AZURE_SUBSCRIPTION_ID` - Azure Subscription ID
- `AKS_CLUSTER_NAME` - AKS cluster name
- `AKS_RESOURCE_GROUP` - AKS resource group

### Infrastructure Secrets
- `POSTGRES_PASSWORD` - PostgreSQL password
- `RABBITMQ_PASSWORD` - RabbitMQ password
- `REDIS_PASSWORD` - Redis password

## Required Repository Setup

### 1. Environment Protection Rules

Configure in **Settings → Environments**:

**Development:**
- No protection rules (auto-deploy)

**Staging:**
- Optional: Required reviewers for manual approvals

**Production:**
- ✅ Required reviewers (at least 1-2 approvers)
- ✅ Deployment branches: Only tags matching `v*.*.*`
- ✅ Optional: Deployment delay (wait timer)

### 2. Branch Protection Rules

For `main` branch:
- ✅ Require pull request before merging
- ✅ Require status checks: `CI - Build and Test All`
- ✅ Require conversation resolution
- ⚠️ Optional: Require code review approval

### 3. GitHub Container Registry

Enable GitHub Packages:
- ✅ Package visibility: Private (or Public)
- ✅ Automatic package deletion for untagged images (optional)

## Next Steps (TODO)

### 1. Create Dockerfiles

Each service needs a Dockerfile. Example for Basket.API:

```dockerfile
# src/Basket.API/Dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0-preview AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:10.0-preview AS build
WORKDIR /src
COPY ["src/Basket.API/Basket.API.csproj", "src/Basket.API/"]
COPY ["src/eShop.ServiceDefaults/eShop.ServiceDefaults.csproj", "src/eShop.ServiceDefaults/"]
RUN dotnet restore "src/Basket.API/Basket.API.csproj"
COPY . .
WORKDIR "/src/src/Basket.API"
RUN dotnet build "Basket.API.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "Basket.API.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Basket.API.dll"]
```

**Required Dockerfiles:**
- [ ] src/Basket.API/Dockerfile
- [ ] src/Catalog.API/Dockerfile
- [ ] src/Ordering.API/Dockerfile
- [ ] src/Identity.API/Dockerfile
- [ ] src/Webhooks.API/Dockerfile
- [ ] src/PaymentProcessor/Dockerfile
- [ ] src/OrderProcessor/Dockerfile
- [ ] src/WebApp/Dockerfile
- [ ] src/WebhookClient/Dockerfile

### 2. Create Kubernetes Manifests

Create K8s manifests for each environment:

```
k8s/
├── dev/
│   ├── basket-api/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── configmap.yaml
│   ├── catalog-api/
│   └── ...
├── staging/
│   └── (same structure)
└── prod/
    └── (same structure)
```

Example deployment:

```yaml
# k8s/dev/basket-api/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: basket-api
  namespace: NAMESPACE
spec:
  replicas: 2
  selector:
    matchLabels:
      app: basket-api
  template:
    metadata:
      labels:
        app: basket-api
    spec:
      containers:
      - name: basket-api
        image: IMAGE_NAME:IMAGE_TAG
        ports:
        - containerPort: 8080
        env:
        - name: ASPNETCORE_ENVIRONMENT
          value: "ENVIRONMENT"
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

### 3. Configure Azure Resources

- [ ] Create AKS clusters (dev, staging, prod)
- [ ] Set up Azure AD App Registration for OIDC
- [ ] Configure managed identities
- [ ] Set up Azure Container Registry (or use ghcr.io)
- [ ] Configure networking and ingress

### 4. Optional: Create Helm Charts

Instead of raw manifests, create Helm charts:

```
charts/
└── eshop/
    ├── Chart.yaml
    ├── values.yaml
    ├── values-dev.yaml
    ├── values-staging.yaml
    ├── values-prod.yaml
    └── templates/
        ├── basket-api/
        ├── catalog-api/
        └── ...
```

## Troubleshooting

### Build failures

Check logs in GitHub Actions:
- Verify .NET SDK version matches `global.json`
- Check for NuGet package restore issues
- Verify dependencies are available

### Deployment failures

Common issues:
- **Image not found**: Ensure `package-services` ran successfully
- **AKS auth failed**: Verify Azure secrets are correct
- **Pod CrashLoopBackOff**: Check pod logs with `kubectl logs`
- **Database connection**: Verify infrastructure deployed successfully

### Rollback

To rollback a failed deployment:
1. Go to **Actions** tab
2. Find successful previous deployment
3. Re-run that workflow
4. Or use `kubectl rollout undo`

## Monitoring

After deployment, monitor:
- **Pod health**: `kubectl get pods -n <namespace>`
- **Logs**: `kubectl logs -f <pod-name> -n <namespace>`
- **Events**: `kubectl get events -n <namespace>`
- **Resource usage**: `kubectl top pods -n <namespace>`

## Contributing

When adding new services:
1. Add to `ci-build-test.yml` matrix
2. Add to `package-services.yml`
3. Add to deployment workflows
4. Create Dockerfile and K8s manifests

## Support

For issues with workflows:
- Check workflow run logs in Actions tab
- Review this documentation
- Check GitHub Actions documentation
- Consult with DevOps team

---

**Generated:** 2025-10-21
**Version:** 1.0.0
**Maintainer:** DevOps Team
