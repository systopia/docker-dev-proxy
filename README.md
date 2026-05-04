# Traefik

Local Traefik reverse proxy for `*.systopia.local` dev containers.

## What's in here

- `docker-compose.yml` — Traefik v3 service, joined to the external `proxy` network
- `traefik.yml` — static config (entrypoints, docker + file providers, http→https redirect)
- `dynamic/tls.yml` — wildcard cert wiring
- `certs/` — `wildcard.pem` / `wildcard-key.pem` for `*.systopia.local` (mkcert)

## Setup

Create the shared network once:

```sh
docker network create proxy
```

Drop the wildcard cert into `certs/` (generate with mkcert if you don't have one):

```sh
mkcert -cert-file certs/wildcard.pem -key-file certs/wildcard-key.pem "*.systopia.local" systopia.local
```

Add the hostnames you need to `/etc/hosts` pointing at `127.0.0.1`.

## Run

```sh
docker compose up -d
```

Dashboard: https://traefik.systopia.local

## Adding a service

Attach the container to the `proxy` network and label it:

```yaml
labels:
  - traefik.enable=true
  - traefik.docker.network=proxy
  - traefik.http.routers.myapp.rule=Host(`myapp.systopia.local`)
  - traefik.http.routers.myapp.entrypoints=websecure
  - traefik.http.routers.myapp.tls=true
  - traefik.http.services.myapp.loadbalancer.server.port=80
```

Port 80 redirects to 443, TLS terminates here using the wildcard cert.
