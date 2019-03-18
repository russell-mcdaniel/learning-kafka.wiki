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

> `test-client.exe [manage | produce | consume] --bootstrap {server:port} [verb-specific options]`

* **manage**.
* **produce**.
* **consume**.
* **bootstrap**.

Manage Options

> `test-client.exe manage --bootstrap {server:port} --scope {broker | topic} --action {list | describe | create | configure | delete } --name {broker / topic name} --partitions {partitions} --replicationfactor {replication factor}`

* **scope**.
* **action**.
* **name**.
* **partitions**. The number of partitions to create for a new topic.
* **replicationfactor**. The replication factor to apply to each partition during topic creation.

Produce Options

> `test-client.exe produce --bootstrap {server:port} --topic {topic name} --rate {rate} --size {size} --threads {threads}`

* **topic**. The name of the topic to produce to.
* **rate**. The rate in messages per minute for producing messages to a topic. For topics with multiple partitions, the messages will be distributed evenly across its partitions.
* **size**. The size of the messages to produce (in bytes).
* **threads**. The number of threads created to produce messages. If the number of threads is less than the number of partitions, the partitions will be distributed across the available threads. If the number of threads is greater than the number of partitions, the threads will be distributed across the partitions. If the number of threads and partitions do not divide evenly, there will be unbalanced workloads on threads or message volumes on partitions.

Consume Options

* **topic**. The name of the topic to consume from.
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
