# CPA Capacity Retry Deployment Prep

This directory is a staging reference for the `codex-stats.machine-pulse.net`
CPA deployment. It documents the exact host-side changes to apply only after an
explicit upgrade command.

Current production host:

- EC2: `ubuntu@3.236.214.203`
- Compose dir: `/opt/cli-proxy-api`
- Current image: `eceasy/cli-proxy-api:v7.0.2`
- Candidate image: `ghcr.io/freeman-mp/cliproxyapi:capacity-retry-v7.2.41-<short-sha>`

Do not apply these changes until the upgrade is approved.

## docker-compose.yml change

Replace only the `cli-proxy-api` image line:

```diff
 services:
   cli-proxy-api:
-    image: eceasy/cli-proxy-api:v7.0.2
+    image: ghcr.io/freeman-mp/cliproxyapi:capacity-retry-v7.2.41-<short-sha>
```

Keep the existing volumes, ports, restart policy, and external
`new-api_new-api-network` network unchanged.

## config.yaml change

Add the request retry settings at top level, for example after
`usage-statistics-enabled: true`:

```diff
 usage-statistics-enabled: true
+request-retry: 3
+max-retry-interval: 5
+max-retry-credentials: 0
+streaming:
+  bootstrap-retries: 3
 remote-management:
```

Keep `routing.session-affinity: true` unchanged. This preserves session affinity
while allowing capacity errors with `Retry-After` to retry another usable auth
inside the same request.

## Apply commands

```bash
ssh -i ~/.ssh/id_rsa ubuntu@3.236.214.203
cd /opt/cli-proxy-api
sudo cp docker-compose.yml docker-compose.yml.bak-$(date +%Y%m%d-%H%M%S)
sudo cp config.yaml config.yaml.bak-$(date +%Y%m%d-%H%M%S)

# Edit docker-compose.yml and config.yaml as above, then:
docker compose pull cli-proxy-api
docker compose up -d cli-proxy-api
```

## Rollback commands

```bash
ssh -i ~/.ssh/id_rsa ubuntu@3.236.214.203
cd /opt/cli-proxy-api

# Either restore the timestamped backups created during upgrade, or minimally:
sed -i 's#ghcr.io/freeman-mp/cliproxyapi:capacity-retry-v7.2.41-[^[:space:]]*#eceasy/cli-proxy-api:v7.0.2#' docker-compose.yml

# Remove the added retry keys from config.yaml if not restoring a backup:
# request-retry, max-retry-interval, max-retry-credentials, streaming.bootstrap-retries

docker compose pull cli-proxy-api
docker compose up -d cli-proxy-api
docker image inspect eceasy/cli-proxy-api:v7.0.2 >/dev/null
```

## Verification

```bash
docker compose ps cli-proxy-api
docker inspect cli-proxy-api --format '{{.Config.Image}}'
docker logs --tail=120 cli-proxy-api
curl -fsS http://127.0.0.1:8317/ || true
```
