# Docker Containerization Module

A hands-on project covering Docker containerization concepts, built as part
of the Cognizant Digital Nurture 5.0 Java Full Stack Engineer track. Rather
than just documentation, this repo contains a real, runnable multi-container
app that exercises every concept in the module.

## Learning Objectives

- Explain the concept and features of Docker.
- List the basic Docker commands.
- Explain the concepts of Docker storage, networking, and orchestration.

## The Demo App

A minimal Flask API (`app/app.py`) with a `/visits` endpoint that increments
a counter stored in Redis — small enough that the *containerization* is the
point, not the app logic.

```
┌─────────────┐        demo-net (bridge)        ┌──────────────┐
│   web        │ <----------------------------> │   cache        │
│  (Flask +    │      resolves "cache" via        │  (redis:7-    │
│  gunicorn)   │      Docker's embedded DNS        │  alpine)      │
│  port 5000   │                                   │               │
└─────────────┘                                   └───────┬──────┘
      ↑                                                    │
  published to                                     redis-data volume
  host:5000                                        (persists restarts)
```

## Running It

Requires Docker Desktop or Docker Engine + Compose installed locally (not
available in the environment this repo was authored in — see the note at
the bottom).

```bash
docker compose up --build
```

Then:

```bash
curl http://localhost:5000/            # basic info + container hostname
curl http://localhost:5000/visits      # increments a Redis-backed counter
curl http://localhost:5000/healthz     # liveness check
```

Stop everything:

```bash
docker compose down          # keeps the redis-data volume (counter persists)
docker compose down -v       # also wipes the volume (counter resets to 0)
```

## Documentation

| Doc | Covers |
|---|---|
| [`docs/01-basic-docker-commands.md`](docs/01-basic-docker-commands.md) | `run`, `ps`, `stop`, `rm`, `images`, `rmi`, `pull`, `exec` |
| [`docs/02-docker-run.md`](docs/02-docker-run.md) | `docker run` flags in depth: naming, detached mode, interactive mode, port publishing, `--rm` |
| [`docs/03-docker-images.md`](docs/03-docker-images.md) | What an image is, layers, container layer, base images, manifests, registries, build context |
| [`docs/04-docker-compose.md`](docs/04-docker-compose.md) | What Compose is, its benefits, commands, and this repo's `docker-compose.yml` explained section by section |
| [`docs/05-docker-engine.md`](docs/05-docker-engine.md) | CLI, REST API, and the daemon — how they fit together |
| [`docs/06-docker-storage-and-networking.md`](docs/06-docker-storage-and-networking.md) | Storage drivers, volumes vs bind mounts, default vs custom networks |
| [`docs/07-container-orchestration.md`](docs/07-container-orchestration.md) | What orchestration is and why, Kubernetes basics, orchestration vs. plain Docker |

## Project Structure

```
docker-module12/
├── app/
│   ├── app.py                # Flask API (visit counter backed by Redis)
│   ├── requirements.txt
│   ├── Dockerfile             # multi-stage build, non-root user, HEALTHCHECK
│   └── .dockerignore
├── docker-compose.yml         # web + cache services, custom network, named volume
└── docs/                      # one file per module topic
```

## A Note on How This Was Built

This project was assembled in a sandbox without a Docker daemon available,
so the Dockerfile and Compose file couldn't be build/run-tested end-to-end
here — but the Flask app logic itself was tested directly with Python
(including its graceful degradation when Redis is unreachable). Both files
follow standard, widely-used Docker patterns (multi-stage builds, non-root
users, named volumes, custom bridge networks, health checks). Run `docker
compose up --build` locally as your first step to confirm it builds clean
in your environment — and if anything needs adjusting, it's contained to the
`app/Dockerfile` or `docker-compose.yml`, not the underlying app logic.

## Author

Pradheep Raj — Cognizant Digital Nurture 5.0, Java Full Stack Engineer track.
