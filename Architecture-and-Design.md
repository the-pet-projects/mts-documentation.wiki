![Micro Transactions System Architecture and Design](https://drive.google.com/uc?export=download&id=0B3SUAXXq1JpLQ2pNc3hCdVdYTWc)

# Brief explanation of each component

## Transactions

### Micro Transactions API

This API is responsible for queries and commands that deal with micro transactions. It is designed following the CQRS pattern.

Endpoints related to Commands will follow a RESTful design and will be asynchronous.
Query endpoints will either be implemented in GraphQL or REST (not decided yet).

### Stores

Query Store will be implemented using Cassandra or ElasticSearch (not decided yet).
Event Store will be implemented using Cassandra.

### Updater (event hander) and command handler

We haven't decided which technology to use for these two components. We will probably use Akka .NET or TPL Dataflow if we stick to .NET or .NET Core. If we decide to use a different language then we might use Akka in Scala or we might even try out Storm? Who knows... but we'll probably use Akka .NET.

# Message Broker

Since we want to implement CQRS and event sourcing, we need a message broker! We will use Apache Kafka.

# Management API

This is a simple REST API that exposes CRUD functionality over users and items. Both of these resources are related to transactions since a transaction must be associated with a user and a transaction must contain one or more associated items.

# Events API

This API will allow clients to be notified of some events that occur within the micro transactions service. We are thinkng about using SignalR for this feature.