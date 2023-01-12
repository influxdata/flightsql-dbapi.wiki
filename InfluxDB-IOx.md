## Connecting

InfluxDB IOx requires `bucket-name` or `bucket-id` to be presented as gRPC metadata in Flight SQL requests. When creating a `FlightSQLClient` directly this means providing these keys in the `metadata` dictionary. When dialing via SQLAlchemy's DSN you will add `bucket-name`/`bucket-id` as additional query parameters.

### Directly with Client

```python3
from flightsql import FlightSQLClient

client = FlightSQLClient(
  host="eu-central-1-1.aws.cloud2.influxdata.com",
  token="INFLUXDBTOKEN",
  metadata={"bucket-name": "_tasks"},
)
```

### DB API 2 Interface

Same as [Directly with Client](#directly-with-client), but passing the `client` into `connect`.

```python3
from flightsql import FlightSQLClient, connect

client = FlightSQLClient(
  host="eu-central-1-1.aws.cloud2.influxdata.com",
  token="INFLUXDBTOKEN",
  metadata={"bucket-name": "_tasks"},
)
conn = connect(client)
```

### SQLAlchemy with the DataFusion Dialect

```python3
import flightsql.sqlalchemy
from sqlalchemy.engine import create_engine

engine = create_engine("datafusion+flightsql://eu-central-1-1.aws.cloud2.influxdata.com:443?token=INFLUXDBTOKEN&bucket-name=_tasks")
```