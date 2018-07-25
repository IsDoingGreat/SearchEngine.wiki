# Assuming Java is installed.

# Getting Started

* sudo apt-get update -y
* sudo apt-get upgrade -y

# Step 1: Download the code
[Download](https://www.apache.org/dyn/closer.cgi?path=/kafka/1.1.0/kafka_2.11-1.1.0.tgz) the 1.1.0 release and un-tar it.
* tar -xzf kafka_2.11-1.1.0.tgz
* cd kafka_2.11-1.1.0

# Step 2: Start the Zookeeper and Kafka server
Zookeeper server:
* bin/zookeeper-server-start.sh config/zookeeper.properties

Kafka server:
* bin/kafka-server-start.sh config/server.properties

# Step 3: Create a topic

Create test topic command:
* bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test

See that topic if we run the list topic command:
* bin/kafka-topics.sh --list --zookeeper localhost:2181

# Step 4: Send some messages
* bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
This is a message

# Step 5: Start a consumer
* bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning

# Problems and solutions
