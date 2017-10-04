## Micro Transactions API

This API is responsible for queries and commands that deal with micro transactions. It is designed following the CQRS and Event Sourcing patterns.

Endpoints related to Commands will follow a RESTful design and will be asynchronous.
Query endpoints will either be implemented in GraphQL or REST (not decided yet).

You can find the repo for this component [here.](https://github.com/the-pet-projects/mts-transactions-api)

## Stores

Query Store will be implemented using Cassandra or ElasticSearch (not decided yet).
Event Store will be implemented using Cassandra.

## Updater (event hander) and command handler

We haven't decided which technology to use for these two components. We will probably use Akka .NET or TPL Dataflow if we stick to .NET or .NET Core. If we decide to use a different language then we might use Akka in Scala or we might even try out Storm? Who knows... but we'll probably use Akka .NET.

You can find the repo for the command handler [here.](https://github.com/the-pet-projects/mts-command-handler)

You can find the repo for the updater [here.](https://github.com/the-pet-projects/mts-updater)
