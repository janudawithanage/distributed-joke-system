# Known Limitations

## The Azure Environment No Longer Exists

The deployment ran on a temporary Azure subscription that has since expired. The four VMs, their networking and the resource group are gone, so there is no live environment to point at and no public endpoints to demo.

**What to use instead:**
- The full system runs in local Docker (`docker compose up -d`)
- `node test-flows.js` exercises the whole pipeline end to end against that local stack

**Re-provisioning is not a single `terraform apply`.** The Terraform in `infra/terraform/` provisions the moderate VM and the Kong VM, but it reads the resource group, virtual network and subnet via `data` sources rather than creating them, and it assumes VM1 and VM2 already exist. Against a fresh subscription you would need to:

1. Create the resource group, VNet and subnet, and stand up VM1 and VM2 (see [DEPLOYMENT.md](DEPLOYMENT.md))
2. Set the new `subscription_id` and IP values in `terraform.tfvars`
3. Then run `terraform apply` for VM3 and VM4

The commands below only work while such an environment is live:

```bash
# Get current Kong IP
terraform -chdir=infra/terraform output -raw kong_public_ip

# Run smoke test against Azure
./infra/scripts/smoke-test.sh <kong_public_ip>

# Force redeploy all services
./infra/deploy.sh
```

---

## TLS Certificate is Self-Signed

The Kong TLS certificate in `infra/kong/certs/` is self-signed. Browsers show a security warning; use `curl -k` or accept the browser warning for testing.

Replacing with a Let's Encrypt certificate is straightforward but not implemented in this project.

---

## MongoDB Support is Secondary

`DB_TYPE=mongo` is supported by `joke-service` and `etl-service`, but:
- The automated test suite (`test-flows.js`) runs against MySQL only
- The production Azure topology uses MySQL exclusively
- MongoDB mode is available for local experimentation; it has not been stress-tested

---

## Single-Node RabbitMQ

RabbitMQ runs as a single container with no message persistence beyond standard queue durability. If VM2 is forcibly stopped while messages are in-flight, unacked messages in the `submit` queue may be lost.

For this project's scope, a single-node broker is sufficient.

---

## Rate Limiting Scope

Only `GET /joke/:type` is rate-limited (5 req/min per IP). The `/submit` endpoint has no rate limiting, which would be a concern in a real production deployment. This was considered acceptable for this project's scope.

---

## No Role-Based Moderation

`moderate-service` checks for an authenticated session (`requiresAuthJson`) but does not enforce a moderator role from the Auth0 token. Any authenticated user can approve or reject jokes. Adding role claims to the Auth0 token and checking them in `requiresModeratorRoleJson` is implemented but not enforced by default.

---

## ETL Service Uses Build-on-VM by Default

`vm1-compose.yml` uses `build: ./etl-service` rather than a pre-built Docker Hub image. The `deploy-etl.yml` CI/CD workflow sets `ETL_IMAGE` in `.env` to switch to the pre-built image, but this only applies after the first CI/CD run. The initial deployment always builds from source on the VM.
