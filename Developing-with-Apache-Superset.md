## Installation

1. Clone the [Superset](https://github.com/apache/superset) repository:
    ```shell
    git clone https://github.com/apache/superset.git
    ```
1. Within the Superset repository create the following file:
    ```
    # docker/requirements-local.txt
    https://github.com/influxdata/flightsql-dbapi/tarball/main#egg=flightsql-dbapi
    ```

    This file instructs Superset to download and install our Python package in all running containers.
1. Start Superset:
    ```shell
    $ docker-compose -f docker-compose-non-dev.yml up
    ```

## Connecting to an upstream server

1. Log into the server at `http://localhost:8088` with the credentials `admin`/`admin`.
1. Add a Database Connection of type "Other" with the following DSN:

   ```
   datafusion+flightsql://user:pass@host:port[?token=<token>]
   ```

## Vendor Specific DSNs

- **InfluxDB IOx:** `datafusion+flightsql://host:443?token=<influxdb-token>&bucket-name=<bucket-name>`