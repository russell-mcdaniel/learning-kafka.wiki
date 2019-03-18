## Overview

The test client provides commands to demonstrate Kafka features and exercise the broker for simple benchmarking purposes. The client supports basic broker administration, message producing, and message consuming tasks.

## Features

#### Administration

Provides topic management functions.

**Scope**

* Broker.
* Topic.

**Actions**

* List. Basic configuration information and statistics.
* Describe. Detailed configuration and state information for a specific broker or topic.
* Create.
* Configure.
* Delete.

#### Message Production

* Generate messages.

#### Message Consumption

* Consume messages.

## Command Line

Verbs

> `test-client.exe [manage | produce | consume] [options]`

Manage Options

> `test-client.exe manage --bootstrap {server:port} --scope {broker | topic} --action {list | describe | create | configure | delete } --name {broker / topic name}`

* **bootstrap**.
* **scope**.
* **action**.
* **name**.

Produce Options

* **topic**.
* **partitions**. Creates a thread per partition.
* **rate**. The rate in messages/minute to produce messages to a topic. For topics with multiple partitions, the messages will be distributed evenly across its partitions.

Consume Options

* **topic**.
* **rate**. The maximum rate to consume messages from a topic.

---

***Temporary content migrated from README:***

## Design

**Producer**

Each producer instance posts messages to one topic.

Command Line

> `producer.exe --topic "topic-name" --partitions # --rate # --size #`

* topic. Target topic for messages.
* partitions. Posts messages to partitions in a round-robin fashion.
* rate. Messages per minute.
* size. Message size in bytes. Consider support for randomization range.

**Consumer**

> `consumer.exe --topic "topic-name" --consumerid "consumer-id" --groupid "{group-id}"`

**Coordinator**

Launches a set of producer and consumer instances as specified in the run scenario file.
