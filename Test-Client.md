## Overview

The test client provides commands to demonstrate Kafka features and exercise the broker for simple benchmarking purposes. The client supports basic broker administration, message producing, and message consuming tasks.

## Features

#### Administration

* Describe broker configuration.
* List topics. Includes configuration (partitions, replication) and statistics (messages).
* Create topics.
* Delete topics.

#### Message Production

* Generate messages.

#### Message Consumption

* Consume messages.

## Command Line

> `test-client.exe [manage | produce | consume] --topic {topic name} --`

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
