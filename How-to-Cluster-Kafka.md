1. open `server.properties`
2. change these settings:
    * change `broker.id`. this should be unique in cluster
    * change `listeners=PLAINTEXT://[yourIp]:9092`
    * change `zookeeper.connect=[IP1]:2181,[IP2]:2181,[IP3]:2181` to point to zookeepers.