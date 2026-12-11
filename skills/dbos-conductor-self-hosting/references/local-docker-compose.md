---
title: Run a Local Trial with Docker Compose
impact: HIGH
impactDescription: A working Conductor and Console on one machine, on current images
tags: docker, docker compose, local, trial, conductor, console, postgres, upgrade, healthz, expired key
---

## Run a Local Trial with Docker Compose

For a trial, run Conductor, the DBOS Console and Conductor's Postgres on one machine with Docker Compose and a trial license key. Pull the images before starting: Docker Compose doesn't update an image that is already on the machine, so a plain `docker compose up` can run months-old Conductor and Console images. Wait for the health checks, then confirm the license activated. This setup has no authentication and runs Postgres in a container, so it is not a production deployment (see [production-deployment](production-deployment.md)).

**Incorrect (stale local images, no check that Conductor started):**

```bash
docker compose up -d
# Reuses whatever dbosdev/conductor and dbosdev/console images are already local,
# and returns before Conductor has validated its license (or exited)
```

**Correct (current images, wait for health, confirm the license):**

```bash
export DBOS_CONDUCTOR_LICENSE_KEY="<trial license key>"   # or put it in a gitignored .env
curl -sSfLO https://docs.dbos.dev/conductor/docker-compose.yml
docker compose pull
docker compose up -d --wait
docker compose logs conductor | grep "License activated"
curl -f http://localhost:8090/healthz
```

A healthy start logs `Conductor License activated` with the license type, then `Granted all entitlements to self-hosted organization`. The Console is at http://localhost, and applications on the host connect to `ws://localhost:8090/`.

Ports:
- The Compose file publishes Conductor on port 8090 and the Console on port 80. Without OAuth they have no authentication (see [production-authentication](production-authentication.md))
- If port 80 is taken, set `DBOS_CONSOLE_PORT` (for example `DBOS_CONSOLE_PORT=8081`) and open http://localhost:8081
- An application running in a container reaches Conductor at `ws://conductor:8090/` as a service in the same Compose project, not at `localhost`

Upgrading:
- Pull and recreate: `docker compose pull && docker compose up -d --wait`. Applications reconnect on their own
- To pin versions instead of `latest`, tag each image with a release from Docker Hub (for example `dbosdev/conductor:0.22.0` and `dbosdev/console:0.6.43`). The two are versioned separately, so pick a Console release no newer than the Conductor release

Replacing an expired trial key:

```bash
export DBOS_CONDUCTOR_LICENSE_KEY="<new license key>"
docker compose up -d --wait conductor   # recreates Conductor with the new key
```

Registered applications, API keys and settings are in Postgres, so they survive the restart.

Stopping:
- `docker compose stop` stops the containers; `docker compose up -d --wait` resumes them
- `docker compose down` removes the containers but keeps Conductor's database volume
- `docker compose down -v` also deletes Conductor's database: registered applications, API keys and settings. Your applications' own system databases are separate and unaffected

Reference: [Self-Hosting Guide: Trying It Locally with Docker Compose](https://docs.dbos.dev/conductor/self-hosting/hosting-conductor#trying-it-locally-with-docker-compose)
