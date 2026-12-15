# Farmer Registry Dashboard API

The **dashboard service** of the OpenG2P farmer registry: a read-only HTTP service that serves
aggregate statistics about the registry to the OAN dashboards. It exposes one endpoint per dashboard
chart and computes each response from the registry's materialized reporting views (`fr_rpt_farmer`,
`fr_rpt_land`).

Each registry (farmer, livestock, crop, …) publishes its statistics through its own dashboard
service, and all of them share one HTTP contract. This service is the reference implementation of
that pattern. It is the only component that holds credentials for the farmer registry database:
the dashboards call the service and never the database.

- **Stack:** Python 3.11, FastAPI, asyncpg, gunicorn with Uvicorn workers
- **Consumer:** the OAN dashboards backend-for-frontend (BFF), which caches responses
- **Data:** aggregates only. The service never returns names, identifiers, contact details or
  coordinates

## Quick start

```bash
cp .env.example .env              # point DATABASE_URL at farmer_registry_db
docker compose up -d --build      # serves on http://localhost:8005
curl http://localhost:8005/health
curl "http://localhost:8005/api/v1/charts/farmerKpis?region=ET04"
```

Interactive OpenAPI docs are served at `http://localhost:8005/docs`.

A Postman collection with every endpoint is in `postman/`. Each request has contract tests, and the
filters are included but disabled. Import it, and set the `baseUrl` variable to the service's
address (default `http://localhost:8005`). To run it from the command line:

```bash
npx newman run "postman/Farmer Registry Dashboard Service.postman_collection.json" \
  --env-var baseUrl=http://localhost:8005
```

## Endpoints at a glance

| Endpoint | Returns |
| --- | --- |
| `GET /health` | Liveness and database connectivity |
| `GET /api/v1/charts/farmerKpis` | Headline totals: farmers, gender split, land area, owned land |
| `GET /api/v1/charts/farmersByRegion` | Farmers per top-level administrative unit |
| `GET /api/v1/charts/farmersByZone`, `farmersByWoreda`, `farmersByKebele` | Farmers per unit at levels 2–4, for map drill-down |
| `GET /api/v1/charts/farmersByFarmerId` | Farmers with and without a farmer ID |
| `GET /api/v1/charts/farmersByGender` | Farmers per gender |
| `GET /api/v1/charts/farmersByType` | Farmers per main farming type |
| `GET /api/v1/charts/farmersByAgeAndGender` | Farmers per age band and gender |
| `GET /api/v1/charts/farmersByEducation` | Farmers per education level |
| `GET /api/v1/charts/farmersByRecordState` | Farmers per record status |
| `GET /api/v1/charts/landTenureSplit` | Parcels and hectares per tenure type |
| `GET /api/v1/charts/registryTrendByMonth` | Registrations and land area per month |
| `GET /api/v1/charts/registryCoverage` | Administrative units covered, per level |

All chart endpoints accept the same filters: `region`, `zone`, `woreda`, `kebele`, `farmingType`
and `recordState`. See the [API reference](docs/api-reference.md) for the full contract.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture](docs/architecture.md) | Where the service sits, data flow, data sources, design decisions |
| [API reference](docs/api-reference.md) | Every endpoint, parameter and response field, with examples |
| [Configuration](docs/configuration.md) | Environment variables |
| [Development](docs/development.md) | Local setup, tests, linting, adding an endpoint |
| [Deployment and operations](docs/deployment.md) | Container image, sizing, health checks, monitoring, troubleshooting |
| [Security](docs/security.md) | Threat model, SQL-injection controls, network exposure, data protection |
| [AGENTS.md](AGENTS.md) | Rules for contributors and coding agents working in this repository |

## License

MIT. See [LICENSE](LICENSE).

## Continuous validation

See [ci/README.md](ci/README.md) for isolated PostgreSQL contract/auth tests,
GitHub checks and the validation-only Jenkins entry. Image publication and
deployment remain owned by the Farmer registry.

## Branches, environments and promotion

| Branch | Purpose | Deploys to |
| --- | --- | --- |
| `develop` | Integration branch. Every change is a pull request into `develop`. | New Dev |
| `staging` | What runs on staging. Changes only through a promotion pull request. | staging |
| `main` | Released code; release tags are cut here. Only code staging ran (checked). | prod (ATI), by digest, through farmer-registry's gated operator job |

1. Branch from `develop` (`feat/...`, `fix/...`, `ci/...`, `docs/...`) and open the pull request against `develop`. Merge once the checks are green and the change is reviewed.
2. The merge builds and delivers to New Dev automatically.
3. **Promotion:** a maintainer opens one pull request `develop` → `staging` and merges it with a merge commit (no squash or rebase, so `staging` keeps the commits New Dev ran). The push to `staging` builds and delivers to staging. Staging builds are started only by that push, never by a branch scan.
4. Never commit to `staging` directly. A fix goes into `develop` first and is promoted.
5. Release: pull request `staging` → `main` after staging sign-off, merged with a merge commit, then tag. CI refuses a pull request into `main` from any branch but `staging`, and a `main` whose tree is not the tree of a `staging` commit (`ci/check_promotion.sh`).

Requested protection for `develop` and `staging` (set by an organisation admin): pull request required, checks green, no force push, no deletion. The default branch should be `develop`.

**This repository**

- Jenkins job: OAN Registries & Dashboard » farmer-registry-dashboard-api (checks only)
- `develop`: checks; the farmer-registry develop build packages the image and deploys it to New Dev
- `staging`: checks; staging runs the image of the farmer-registry build that is promoted. Promote this repository together with farmer-registry so `staging` here is the commit staging runs
- `main`: checks plus the production gate (main holds only code staging ran; `reports/release.json` archived). Prod does not rebuild: farmer-registry's operator action `dashboard-api-promote-main` copies the digest staging runs to `eoan/farmer-registry/dashboard-api:main-<commit12>`, and `prod-deploy` delivers and verifies it (farmer-registry `docs/operations/dashboard-api-production.md`)
- Versions: built by the owning registry pipeline as `dashboard-api` / `dashboard-ui` with the registry's version (`<version>-develop.<build>`)
