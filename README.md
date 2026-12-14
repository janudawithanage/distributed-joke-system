# Distributed Joke System

A microservices platform where user-submitted jokes pass through human moderation before they are published, built on RabbitMQ, Kong and Docker.

---

## Background

Built as a personal project to practise distributed-systems design. The service boundaries (joke, submit, moderate) follow the public CO3404 Distributed Systems brief, which I used as a requirements spec; all code, infrastructure and tests are my own.

---

## Demo

📹 **Video walkthrough:** _placeholder — add link here_

<!-- TODO: replace the line above with the demo video URL, e.g.
     [![Watch the walkthrough](docs/images/joke-ui.png)](https://youtu.be/VIDEO_ID) -->

**Screenshots** — to be added to [`docs/images/`](docs/images/):

| File | Shows |
|---|---|
| `docs/images/joke-ui.png` | Joke browser, served through Kong |
| `docs/images/submit-ui.png` | Submission form, publishing to the `submit` queue |
| `docs/images/moderate-ui.png` | Moderation queue, Auth0-protected approve / reject |

<!-- Once the files exist, swap the table above for:
![Joke browser](docs/images/joke-ui.png)
![Submit a joke](docs/images/submit-ui.png)
![Moderation queue](docs/images/moderate-ui.png) -->

---

## Architecture

```mermaid
flowchart TB
    client(["Browser / curl"])
    kong["<b>Kong API Gateway</b><br/>TLS · rate limiting · correlation IDs"]

    client -->|"HTTP :8000 · HTTPS :443"| kong

    kong -->|"GET /joke/:type, /types"| joke["<b>joke-service</b>"]
    kong -->|"POST /submit"| submit["<b>submit-service</b>"]
    kong -->|"GET /moderate, POST /moderated"| moderate["<b>moderate-service</b><br/>Auth0 OIDC"]

    submit -->|publish| q1[["submit queue"]]
    q1 -->|consume| moderate
    moderate -->|"approve → publish"| q2[["moderated queue"]]
    q2 -->|consume| etl["<b>etl-service</b>"]
    etl -->|"INSERT joke + type"| db[("MySQL<br/><i>or MongoDB</i>")]
    joke -->|"SELECT"| db

    etl -.->|"on new type"| fx{{"type_update<br/>fanout exchange"}}
    fx -.-> sq[["sub_type_update"]]
    fx -.-> mq[["mod_type_update"]]
    sq -.->|refresh cache| submit
    mq -.->|refresh cache| moderate

    classDef svc fill:#2563eb,stroke:#1e40af,color:#fff
    classDef queue fill:#f59e0b,stroke:#b45309,color:#1c1917
    classDef store fill:#059669,stroke:#047857,color:#fff
    classDef gateway fill:#7c3aed,stroke:#5b21b6,color:#fff
    class joke,submit,moderate,etl svc
    class q1,q2,sq,mq,fx queue
    class db store
    class kong gateway
```

Dotted lines are the **event-carried state transfer** path: when `etl-service` inserts a joke under a brand-new category it publishes the full type list to the `type_update` fanout exchange, and both `submit-service` and `moderate-service` refresh their local caches from their own bound queue. Neither service has to query the database to render a category dropdown.

Full topology including the Azure VM layout, message flow and design decisions → **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**

---

## Highlights

- **Asynchronous moderation pipeline.** A submission returns `202 Accepted` immediately and is durably queued; no joke reaches the database without a human approving it. `etl-service` uses `prefetch(1)` with manual acks, so an approved joke is never lost mid-write.
- **Event-carried state transfer.** New categories propagate over a `type_update` fanout exchange to per-service queues (`sub_type_update`, `mod_type_update`) rather than through synchronous lookups.
- **Kong as the single origin.** Declarative DB-less config covering request routing, TLS termination (on the deployed gateway; HTTP locally), per-route rate limiting (5/min on `GET /joke/:type`, 10/min on `POST /submit`), `Kong-Request-ID` correlation IDs on every request, and IP-restricted access to the RabbitMQ management UI.
- **Auth0 OIDC on moderation.** `moderate-service` sits behind an OIDC login, with a documented `AUTH_ENABLED=false` escape hatch for local development that logs a loud startup warning.
- **Switchable persistence.** `joke-service` and `etl-service` both accept `DB_TYPE=mysql` (default) or `DB_TYPE=mongo`; the adapter branches once at startup and the rest of each service stays storage-agnostic.
- **Infrastructure as code.** Terraform provisions the moderation and Kong VMs end to end — network security groups, public IPs, NICs, the VMs themselves, Docker installation, Kong's declarative config rendered from a template, and a self-signed TLS certificate. The resource group, VNet and the first two VMs were created ahead of it and are consumed as data sources.
- **CI/CD.** Every push and pull request runs syntax checks across all four services plus Docker Compose validation for the root and all three VM compose files; five manual (`workflow_dispatch`) workflows deploy the individual services.
- **End-to-end test suite.** `test-flows.js` runs 59 checks across 12 flows against the live stack — health, joke retrieval, submission validation, rate limiting, the full approve/reject path, ETL persistence, ECST cache propagation, auth modes, failure recovery, edge cases and static assets.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js, Express |
| API Gateway | Kong 3.9 (DB-less declarative config) |
| Messaging | RabbitMQ 3.12 (queues + fanout exchange) |
| Database | MySQL 8.0 (default) · MongoDB 7.0 (optional) |
| Auth | Auth0 (OIDC, Regular Web Application) |
| API docs | Swagger / OpenAPI |
| Containers | Docker, Docker Compose |
| Infrastructure | Terraform, Azure (4 VMs, VNet) |
| CI/CD | GitHub Actions, Docker Hub |
| UI tests | Playwright |

---

## Quick Start (Local Docker)

**Requires:** [Docker Desktop](https://www.docker.com/products/docker-desktop/)

```bash
git clone https://github.com/janudawithanage/distributed-joke-system.git
cd distributed-joke-system
cp .env.example .env          # Auth0 values are optional for local dev
docker compose up -d          # ~30 s for MySQL + RabbitMQ health checks to pass
curl http://localhost:8000/types
```

Everything is reachable through Kong on port `8000`:

| URL | Description |
|---|---|
| http://localhost:8000/joke-ui | Joke browser |
| http://localhost:8000/submit | Submit a joke |
| http://localhost:8000/moderate-ui | Moderation UI (Auth0 login — optional locally) |
| http://localhost:8000/docs | Swagger / OpenAPI docs |
| http://localhost:15672 | RabbitMQ dashboard (`guest` / `guest`) |

<details>
<summary>Direct service ports (bypass Kong — debugging only)</summary>

| Service | Host → container |
|---|---|
| joke-service | `3100` → `4000` |
| etl-service | `3001` → `4001` |
| submit-service | `3200` → `4200` |
| moderate-service | `3300` → `4300` |
| MySQL | `3307` → `3306` |
| MongoDB (`--profile mongo`) | `27017` |

</details>

Full local setup including Auth0 and MongoDB mode → **[docs/LOCAL_RUN.md](docs/LOCAL_RUN.md)**

---

## Testing

With the stack running:

```bash
node test-flows.js
```

On a freshly started stack this reports **59 checks · 58 pass · 0 fail · 1 warning**.

The single warning is expected locally: Kong's `/mq-admin` route is IP-restricted to the Azure VNet range, so the Docker bridge network (`172.x`) is not blocked in local development.

> FLOW 4 deliberately exhausts Kong's rate limits (5/min on `GET /joke/:type`, 10/min on `POST /submit`). Leave ~60 seconds between runs, or the next run's gateway checks return `429` and report 2 spurious failures.

The suite drains the queues before it starts and deletes the rows it created afterwards, so it leaves the database as it found it.

Responsive-UI and accessibility checks run separately through Playwright — see [ui/README.md](ui/README.md):

```bash
npm ci && npm run test:ui
```

Route-by-route reference with curl examples → **[docs/API_OVERVIEW.md](docs/API_OVERVIEW.md)**

---

## Deployment Status

**The Azure environment is offline.** It ran on a temporary subscription that has since expired, so the VMs and their networking no longer exist and there are no live public endpoints.

**Run it locally instead.** The full system runs under Docker Compose, and that is the supported way to evaluate it — every feature described above works end to end on a laptop, including Kong routing, rate limiting, correlation IDs, the moderation pipeline and ECST propagation. TLS is the one exception — the local gateway listens on plain HTTP; the self-signed certificate was generated by Terraform for the Azure Kong VM only.

The Azure topology it ran on was four VMs — joke + ETL + MySQL, submit + RabbitMQ, moderate, and Kong — with only Kong publicly exposed and VM1–VM3 private to the VNet. Standing it up again is not a single `terraform apply`: the Terraform in [infra/terraform/](infra/terraform/) covers the moderate and Kong VMs, but reads the resource group, VNet and subnet as existing data sources, so those and the first two VMs have to be created first against a fresh subscription. See **[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)** for the full sequence.

---

## What I'd Improve Next

- **Replace the self-signed TLS certificate.** Kong currently terminates TLS with a self-signed cert, so browsers warn and `curl` needs `-k`. Let's Encrypt would be the straightforward fix.
- **Enforce moderator roles.** `moderate-service` verifies that a session is authenticated but does not check a role claim, so any authenticated Auth0 user can approve jokes. The role-checking middleware is written but not enforced by default.
- **Rate-limit the write path.** Only `GET /joke/:type` and `POST /submit` are rate-limited at the gateway; the moderation endpoints are more permissive than a real deployment should allow.
- **Harden the broker.** RabbitMQ runs as a single node, so unacked messages in the `submit` queue can be lost if that VM is killed mid-flight. Clustering plus publisher confirms would close the gap.
- **Bring MongoDB to parity.** The Mongo adapter works but is untested under load and the automated suite only exercises MySQL.
- **Pre-build the ETL image.** `etl-service` builds on the VM on first deploy rather than pulling a published image, which makes the initial rollout slower than the others.

Full detail and rationale → **[docs/KNOWN_LIMITATIONS.md](docs/KNOWN_LIMITATIONS.md)**

---

## Documentation

| Document | Contents |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System topology, message flow, project structure, design decisions |
| [docs/LOCAL_RUN.md](docs/LOCAL_RUN.md) | Local setup, Auth0, MongoDB mode, env variables, database schema |
| [docs/API_OVERVIEW.md](docs/API_OVERVIEW.md) | All routes with request/response examples and auth requirements |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Azure provisioning, GitHub Actions CI/CD, redeploy steps, troubleshooting |
| [docs/KNOWN_LIMITATIONS.md](docs/KNOWN_LIMITATIONS.md) | Known gaps, Azure state, and deferred improvements |
| [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) | Current project status: resolved issues, test results, deployment state |
| [ui/README.md](ui/README.md) | Shared UI layer and Playwright check suite |

---

## License

[MIT](LICENSE) © 2026 Januda Withanage
