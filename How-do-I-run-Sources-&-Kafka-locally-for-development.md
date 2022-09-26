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

For the Kafka server, we'll keep the default localhost:2181 for Zookeeper and localhost:9092 for the Kafka server itself. You can run and access the Kafka server by the hostname if preferred, this is done via the ~/deployment/kafka/config/server.properties:

```
listeners=PLAINTEXT://{your_hostname}:9092
advertised.listeners=PLAINTEXT://{your_hostname}:9092
listener.security.protocol.map=PLAINTEST:PLAINTEXT

zookeeper.connect=localhost:2181
```

The `{your_hostname}:9092` portion above must be matched by the Source's environment setup:

```
export QUEUE_HOST={your_hostname}
export QUEUE_PORT=9092
```

they are defined below.


## Setup Sources

Reference URL: https://github.com/RedHatInsights/sources-api

### Clone Sources

```
$ cd ~/deployment
$ git clone git@github.com:RedHatInsights/sources-api.git
```

### Dependencies 

- Ruby (2.5.7+)
  - I have been running with 2.6.5 without any issues
- Postgresql 10


### Setup Ruby Environment

- You can use either rvm or chruby for setting it up. I've been using chruby and ruby-install for this.
```
$ brew install chruby
$ brew install ruby-install
$ ruby-install ruby 2.6.5
$ chruby 2.6.5
```
  
In .bash_profile or setup script:

```
# Setup the Ruby Environment
source /usr/local/share/chruby/chruby.sh
source /usr/local/share/chruby/auto.sh
chruby 2.6.5
```

### Setup Sources

Install the necessary gems:
```
$ gem install bundler
$ cd ~/deployment/sources-api
$ bundle install
```

Configure the database:

```
$ cd ~/deployment/sources-api
$ cp config/database.dev.yml config/database.yml
$ vi config/database.yml
```

For the config/database.yml, I have setup the following for myself, but your might need a different username and password for your Postgresql.

config/database.yml:
```
default: &default
  adapter: postgresql
  encoding: utf8
  host: localhost
  port: 5432
  username: root
  password: cloudmeter
  pool: 5
  wait_timeout: 5
  min_messages: warning

development:
  <<: *default
  database: sources_api_development_cloudmeter
  min_messages: notice

test:
  <<: *default
  database: sources_api_test_cloudmeter

production:
  <<: *default
  database: sources_api_production_cloudmeter
```

Continue setting up the database:

```
$ bin/rake db:create db:migrate db:seed
```


## Setup Environment


In your .bash_profile for some setup environment script:

```
# Setup/Select the Ruby Environment
source /usr/local/share/chruby/chruby.sh
source /usr/local/share/chruby/auto.sh
chruby 2.6.5

# Selecting how Kafka is accessed
export QUEUE_HOST=localhost
export QUEUE_PORT=9092

# Bypass Tenancy/Rbac checks
export BYPASS_TENANCY=true
export BYPASS_RBAC=true

# For sources
export PATH_PREFIX=/api
export APP_NAME="sources"
export SOURCES_PORT=4000
export METRICS_PORT=0
```



# Running Things


## Start Zookeeper

You can run the following in a separate terminal:
```
$ cd ~/deployment/kafka
$ bin/zookeeper-server-start.sh config/zookeeper.properties
```

or in the background if you prefer:
```
$ bin/zookeeper-server-shart.sh config/zookeeper.properties 2>&1 >> zookeeper.log &
```


## Start Kafka

In a separate terminal:

```
$ cd ~/deployment/kafka
$ bin/kafka-server-start.sh config/server.properties
```

or in the background:

```
$ bin/kafka-server-start.sh config/server.properties 2>&1 >> kafka.log &
```


## Setup the topics of interest

This is a one time thing:

```
$ cd ~/deployment/kafka
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 20 --topic platform.topological-inventory.operations-openshift
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 20 --topic platform.topological-inventory.operations-amazon
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 20 --topic platform.topological-inventory.operations-ansible-tower
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 20 --topic platform.sources.event-stream
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 20 --topic platform.sources.status
```


## Start Sources

```
$ cd ~/deployment/sources-api
$ rails -s -p ${SOURCES_PORT} 2>&1
```


## Creating a source and application

The following script creates a source of type Amazon source and creates a cloud-meter application for that source and particular tenant:

```
source_uuid = "1001"
source_name = "testsrc1"
source_type_name = "amazon"
external_tenant = "1102203"

tenant_name = "cloudigrade-customer"
tenant = Tenant.find_or_create_by!(:name => tenant_name, :external_tenant => external_tenant)
puts "Tenant id: #{tenant.id}  external_tenant: #{external_tenant}"

source_type = SourceType.find_by(:name => source_type_name)
puts "Source Type id: #{source_type.id}  name: #{source_type.name}"

source = Source.create(:name => source_name, :tenant => tenant, :uid => source_uuid, :source_type => source_type)
puts "Source id: #{source.id}  uid: #{source.uid}"

application_type = ApplicationType.find_by(:name => "/insights/platform/cloud-meter")
puts "Application Type id: #{application_type.id} name: #{application_type.name}"

application = Application.create(:tenant => tenant, :source => source, :application_type => application_type, :availability_status => "unavailable")
puts "Application id: #{application.id} availability_status: #{application.availability_status}"
```

You can save the script as `create_source_and_application.rb` and run it as follows:

```
$ cd ~/deployment/sources-api
$ bin/rails runner create_source_and_application.rb
```

## Querying Sources

Querying any collection of the local running sources via http can be done as follows:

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

