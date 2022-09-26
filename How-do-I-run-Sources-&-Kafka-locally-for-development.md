## `Draft`

#### `NOTE:` This page needs to be updated, it was written for the Rails based Sources which has now been rewritten in Go, so instructions on running locally is quite different. Also, Rails based Sources is many features behind so it is obsolete for our use.

# How do I run Sources & Kafka locally for development

These instructions allows you to run Kafka, Zookeeper and Sources locally on your development machine. Not for running the Source UI, but rather for interacting with is either via direct rails commands or via the API. It is particular useful for looking at its logs, looking at the API requests as well as Kafka messages coming in.

For these instructions, we'll have the sources and Kafka extracted in a directory ~/deployment, but that can be anywhere else needed.

## Setup Kafka

We will use the Apache Kafka for this setup.

### Download Kafka

```
$ mkdir ~/deployment
$ cd ~/deployment
$ curl https://downloads.apache.org/kafka/3.2.3/kafka-3.2.3-src.tgz -o kafka-3.2.3-src.tgz
$ tar -xf - < kafka-3.2.3-src.tgz
$ ln -s kafka-3.2.3-src kafka
```

### Configuring Kafka

For the Kafka server, we'll keep the default localhost:2181 for Zookeeper and localhost:9092 for the Kafka server itself. 
We will configure this via the ~/deployment/kafka/config/server.properties file:

```
listeners=PLAINTEXT://localhost:9092
advertised.listeners=PLAINTEXT://localhost:9092
listener.security.protocol.map=PLAINTEST:PLAINTEXT

zookeeper.connect=localhost:2181
```

The `localhost:9092` portion above must be matched by the Source's environment setup:

## Setup Sources

Reference URL: https://github.com/RedHatInsights/sources-api-go

While the Ephemeral, Stage and Prod access Sources via the default clowder port of 8000, we'll setup
the local environment to use port 4000.

```
$ http localhost:4000/api/sources/v3/:collection
```

### Clone Sources

```
$ cd ~/deployment
$ git clone git@github.com:RedHatInsights/sources-api-go.git
```

### Dependencies 

- Postgresql 10+ or later
- Create a new database `sources_api_go_development`
- Set owner as "root"
- Set password as "sources"

### Setup Environment for Sources

```
# Kafka related setup
export QUEUE_HOST=localhost
export QUEUE_PORT=9092

# Postgres related setup
export DATABASE_HOST="localhost"
export DATABASE_PORT="5432"
export DATABASE_USER="root"
export DATABASE_PASSWORD="sources"
export DATABASE_NAME="sources_api_go_development"

# Redis related setup
export REDIS_CACHE_HOST="localhost"
export REDIS_CACHE_PORT="6379"

# Sources related setup
export BYPASS_TENANCY=true
export BYPASS_RBAC=true
export PATH_PREFIX=/api
export APP_NAME="sources"
export PORT=4000
export METRICS_PORT=0
```


Download dependencies and run sources in-memory:

```
$ cd ~/deployment/sources-api-go
$ make setup
$ make inlinerun
```

# Running Things


## Start Zookeeper

You can run the following in a separate terminal:

```
$ cd ~/deployment/kafka
$ ./gradlew jar -PscalaVersion=2.13.8    # take a while the first time ~6 minutes
$ bin/zookeeper-server-start.sh config/zookeeper.properties 2>&1 | tee zookeeper.log
```

## Start Kafka

In a separate terminal:

```
$ cd ~/deployment/kafka
$ bin/kafka-server-start.sh config/server.properties 2>&1 | tee kafka.log
```


## Setup the topics of interest

This is a one-time thing:

```
$ cd ~/deployment/kafka
$ bin/kafka-topics.sh --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 20 --topic platform.topological-inventory.operations-satellite
$ bin/kafka-topics.sh --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 20 --topic platform.sources.event-stream
$ bin/kafka-topics.sh --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 20 --topic platform.sources.status
```


## Start Sources

Download dependencies and run sources in-memory:

```
$ cd ~/deployment/sources-api-go
$ make setup
$ make inlinerun
```


## Creating a source and application



## Querying Sources

Querying any collection of the local running sources via `http` can be done as follows:

```
$ http --follow --max-redirects=3 "localhost:4000/api/sources/v3/${COLLECTION}/" | jq
```

Or internal resources as follows:

```
$ http --follow --max-redirects=3 "localhost:4000/internal/v1/${COLLECTION}/" | jq
```

While it's not necessary to send the x-rh-identity header to sources since we told it to bypass the check via the BYPASS_TENANCY environment variable, you can choose to send the identity header for the above test user by adding the X-RH-IDENTITY header with the base64 encoded user identity:

```
IDENTITY="`echo '{
  "identity": {
    "account_number": "1102203",
    "user" : {
      "is_org_admin": true
    }
  }
}' | base64`"
```

Then add to the http command:

```
$ http --follow --max-redirects=3 "localhost:4000/api/sources/v3/${COLLECTION}/" "X-RH-IDENTITY:$IDENTITY" | jq
```

Relevant collections to query:
- application_types
- source_types
- applications
- sources

While testing availability check updates, querying the relevant /api/sources/v3/applications/{id} would return the availability_status, and availability_status_error attributes.

