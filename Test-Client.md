## Overview


## Command Line

> `test-client.exe [manage | produce | consume] `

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
