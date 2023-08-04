# Developer workflow

## Requirements

`docker-compose`: Follow the [instructions](https://github.com/docker/compose#where-to-get-docker-compose) to install it.

## Run Application
`./run_tighlock.sh` - Initialization script.  When run for the first time, it will prompt the user for an API Key and store it in a local `.env` file along with other variables.

For normal developer workflow, should be run without options both when running for the first time or subsequent usage.

### Command Options
- -e: Environment Flag. Controls which docker-compose command to use. Pass `-e prod` when deploying to GCP.

- -i: Interactive flag. Pass `-i non-interactive` if there's no need for the interactive initialization prompt. Ignored when `.env` file already exists in the folder.

- -k: API Key flag. Pass `k PROVIDED_API_KEY` if providing an API key in non-interactive mode. Ignored when `.env` file already exists in the folder.

## Helpful troubleshooting commands

`docker-compose down -v` - Cleans up containers and removes all volumes (Exsting configs will be wiped).

`docker ps` - Check which containers are running and inspect its names and ids.

`docker logs ea5e7d0e277e` - Shows logs for container with the provided id.

`docker exec -ti tightlock_tightlock-api_1 bash` - Runs an interactive bash in the API container (useful to run migrations or inspect logs.)

When making changes to the underlying Postgres DB in the API context:

- `alembic revision --autogenerate -m "Some message"` - Creates a new revision with the changes made to the data models
- `alembic upgrade head` - Applies migrations to DB
- `docker exec -ti tightlock_postgres_1 psql -U tightlock -W tightlock` - Runs Postgres REPL inside DB container (useful for inspecting tables)


# Connections interface

## Common elements

### Schemas

#### ProtocolSchema

#### Schema fields attributes

### Validation

#### ValidationResult

## Sources

## Destinations

