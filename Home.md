This repository is a learning project for Kafka.

## Debugging Information

**Argument Strings**

| Task               | Arguments |
|--------------------|-----------|
| List brokers       | `manage --bootstrap kafka:9092 --scope broker --action list` |
| List topics        | `manage --bootstrap kafka:9092 --scope topic --action list` |
| Create topic       | `manage --bootstrap kafka:9092 --scope topic --action create --name test-topic` |
| Produce messages   | `produce --bootstrap kafka:9092 --topic test-topic --rate 60 --size 1024 --threads 1` |

## Third-Party Libraries

**[Command Line Parser](https://github.com/commandlineparser/commandline).**

**[Confluent Apache Kafka .NET](https://github.com/confluentinc/confluent-kafka-dotnet).**

## Resources

* [Building Apache Kafka cluster using docker-compose and VirtualBox](https://better-coding.com/building-apache-kafka-cluster-using-docker-compose-and-virtualbox/)