# Introduction

Seaweed Message Queue has 
* Structured message : all messages need to have a schema
* Streamed publishing with async acknowledgements
* Messages are stored in Parquet files, for both streaming and batch reading.
* Unlimited storage.
* Scalable stateless message brokers.

# Architecture

The structured messages are published to message brokers, persisted in SeaweedFS, and consumed by message subscribers. To simplify client libraries, a messaging agent with gRPC APIs is introduced, enabling easier client libraries for message publishing and subscribing.
```
  Publishers => gRPC Publish APIs => Agent => Brokers => Agent => gRPC Subscribe APIs => Subscribers
                                                 ^
                                                 |
                                                 v
                                             SeaweedFS
```

The Agent can be run either on the server side, or as a sidecar on each client.

# Features
* Structured Messages: SeaweedFS is used to store unstructured data files, while Seaweed Message Queue is used to store structured messages.
* Messages stored in SeaweedFS can be converted into Parquet files, saving disk space with more efficient columnar compression. 
* The messages in Parquet files can be streamed via Seaweed messaging brokers.
* The Parquet files can be read in batches directly from SeaweedFS.

## Features on Publishing
* Messages published successfully are acknowledged asynchronously.

## Features on Subscribing
* Message consume offsets are tracked and persisted.
* Consumer APIs can process messages in multiple threads while still ensuring serial processing of messages with the same key.

