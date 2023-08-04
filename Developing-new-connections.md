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
```python
  @staticmethod
  def schema() -> Optional[ProtocolSchema]:
    """Returns the required metadata for this source/destination config.
    
    Returns:
      An optional ProtocolSchema object that defines the 
      required and optional metadata used by the implementation
      of this protocol.
    """
    ...
```

#### ProtocolSchema

#### Schema fields attributes

### Validation

```python
  def validate(self) -> ValidationResult:
    """Validates the provided config.
    
    Returns:
      A ValidationResult for the provided config.
    """
    ...
```
#### ValidationResult

## Sources

```python
class SourceProto(Protocol):
  """Common set of methods that must be implemented by all sources."""

  def __init__(self, config: Dict[str, Any]):
    """Init method for SourceProto.
    
    Args:
      config: A dictionnary parsed from the connection config, containing
      the metadata required for the the target source.
    """
    ...

  def get_data(
      self,
      fields: Sequence[str],
      offset: int,
      limit: int,
      reusable_credentials: Optional[Sequence[Mapping[str, Any]]],
  ) -> List[Mapping[str, Any]]:
    """Retrieves data from the target source.
    
    Args:
      fields: A list of fields to be retrieved from the 
        underlying source.
      offset: The offset for the query.
      limit: The maximum number of records to return.
      reusable_credentials: An auxiliary list of reusable credentials
        that may be shared by multiple sources.
    Returns:
      A list of field-value mappings retrieved from the target data source.
    """
    ...
```

## Destinations

```python
class DestinationProto(Protocol):
  """Common set of methods that must be implemented by all destinations."""

  def __init__(self, config: Dict[str, Any]):
    """Init method for DestinationProto.
    
    Args:
      config: A dictionary parsed from the connection config, containing
        the metadata required for the the target destination.
    """
    ...

  def send_data(
      self, input_data: List[Mapping[str, Any]], dry_run: bool
  ) -> Optional[RunResult]:
    """Sends data to the underlying destination API.
    
    Args:
      input_data: A list of key-value mappings representing inputs for the
        target destination. The mapping keys must be a subset of the list 
        retrieved by calling the destinations "fields" method.
      dry_run: A boolean indicating whether or not to actually send
        the data to the destination or if it should only be validated
        (when validation is available).

    Returns:
      An optional RunResult object, that can only be
      None in the event of an unexpected error.
    """
    ...

  def fields(self) -> Sequence[str]:
    """Lists required fields for the destination input data.
    
    Returns:
      A sequence of fields.
    """
    ...

  def batch_size(self) -> int:
    """Returns the required batch_size for the underlying destination API.

    Returns:
      An int representing the batch_size.
    """
    ...
```