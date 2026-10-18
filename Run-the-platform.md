# Run the platform

This page explains how to start the database, `store-service` and the web application with a single command.

## What is started

```mermaid
flowchart LR
    U[You] -->|localhost:3000| F[frontend - nginx]
    F -->|/api| S[store-service :8080]
    S --> D[(db - PostgreSQL)]
    D --- V[(volume db-data)]
```

| Service | Role | Port on your computer |
|---|---|---|
| `frontend` | Web application served by nginx, forwards `/api` | `3000` |
| `store-service` | Catalogue API (Spring Boot) | `8080` |
| `db` | PostgreSQL database | not exposed to your computer |

If you published the database port in `docker-compose.yml`, add it to this table.

## Prerequisites

- Git
- Docker Desktop, **running**
- The three repositories cloned in the same folder:

```text
shoploc/
├── shoploc-infra/
├── store-service/
└── shoploc-frontend/
```

The images are built from the neighbouring folders. Checkout the `develop` branch in each of them and run `git pull` first.

## Start

```bash
cd shoploc-infra
cp .env.example .env        # first time only
docker compose up --build
```

Edit `.env` and set your own values. The `.env` file is ignored by Git, never commit it.

| URL | Description |
|---|---|
| http://localhost:3000 | Web application |
| http://localhost:8080/swagger-ui.html | API documentation (Swagger) |

The first start takes a few minutes because the images are built. The next ones are much faster.

## Check that it works

```bash
docker compose ps
```

The three services must be `running` (and `db` must be `healthy`). Then open http://localhost:3000: the product list must be displayed.

## Stop

```bash
docker compose down        # stop, keep the data
docker compose down -v     # stop and delete the database content
```

The database content is stored in the `db-data` volume, so it survives a restart.

## Update after a code change

```bash
docker compose up --build
```

Without `--build`, Docker reuses the old image. If the page still looks old, hard refresh the browser (`Cmd + Shift + R`): the service worker may keep the previous files.

## Useful commands

```bash
docker compose logs -f store-service     # follow the logs of one service
docker compose logs frontend
docker compose restart store-service
docker compose config                    # check the Compose file
```

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `port is already allocated` | Another program uses the port. Stop it (`docker ps` shows running containers) or change the left number in `ports` (for example `"3001:80"`). |
| `no such file or directory` when building | A neighbouring repository is missing or has a different folder name. Check the layout above. |
| The page opens but the list is empty | Look at `docker compose logs store-service`. The usual cause is wrong database values in `.env`. If you changed them after the first start, run `docker compose down -v` and start again. |
| `store-service` restarts in a loop | The database was not ready or the credentials are wrong. Check `docker compose logs db`. |
| Docker daemon not running | Start Docker Desktop and wait until it is ready. |