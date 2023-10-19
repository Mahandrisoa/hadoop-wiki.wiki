```
version: '3.8'

services:
  zookeeper:
    image: debezium/zookeeper:${DEBEZIUM_VERSION}
    ports:
     - 2181:2181
     - 2888:2888
     - 3888:3888
    networks:
      - debezium_network
    volumes:
      - zookeeper_data:/var/lib/zookeeper/data
      - zookeeper_datalog:/var/lib/zookeeper/datalog

  kafka:
    image: debezium/kafka:${DEBEZIUM_VERSION}
    ports:
     - 9092:9092
    networks:
      - debezium_network
    environment:
     - ZOOKEEPER_CONNECT=zookeeper:2181
    volumes:
      - kafka_data:/kafka/data

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2019-latest
    ports:
     - 1433:1433
    networks:
      - debezium_network
    environment:
     - ACCEPT_EULA=Y
     - MSSQL_PID=Standard
     - SA_PASSWORD=Password!  # Remember to use a secure method to store this in production
     - MSSQL_AGENT_ENABLED=true
    volumes:
      - sqlserver_data:/var/opt/mssql

  connect:
    image: debezium/connect:${DEBEZIUM_VERSION}
    ports:
     - 8083:8083
    networks:
      - debezium_network
    environment:
     - BOOTSTRAP_SERVERS=kafka:9092
     - GROUP_ID=1
     - CONFIG_STORAGE_TOPIC=my_connect_configs
     - OFFSET_STORAGE_TOPIC=my_connect_offsets
     - STATUS_STORAGE_TOPIC=my_connect_statuses
    # For testing newer connector versions, uncomment the volume below
    # volumes:
    #  - ./debezium-connector-sqlserver:/kafka/connect/debezium-connector-sqlserver

networks:
  debezium_network:
    driver: bridge

volumes:
  zookeeper_data:
  zookeeper_datalog:
  kafka_data:
  sqlserver_data:

```

register-sqlserver.json
```
{
    "name":"compteurs-connector",
    "config":{
       "connector.class":"io.debezium.connector.sqlserver.SqlServerConnector",
       "database.hostname":"sqlserver",
       "database.port":"1433",
       "database.user":"sa",
       "database.password":"Password!",
       "database.names":"Technique",
       "topic.prefix":"fullfillment",
       "table.include.list":"dbo.compteurs_index",
       "schema.history.internal.kafka.bootstrap.servers":"kafka:9092",
       "schema.history.internal.kafka.topic":"schemahistory.fullfillment",
       "database.encrypt": "false"
    }
 }
```

┌───────────────┐
│               │
│               │
│  SQL Server   │
│               │
│               │
│               │        ┌───────────────────┐
└────────────┬──┘        │                   │
             │           │  Kafka Connect    │
             └──────────►│       +           │  2
              1          │    Debezium       ├────────┐
                         │                   │        │
                         │                   │        ▼
                         │                   │    ┌────────────┐
                         └───────────────────┘    │            │   5        ┌────────────────────┐
                                                  │   Kafka    ├───────────►│                    │
                                                  │            │            │  spark to create   │
                                                  │            │            │    reports         │
                                                  │            │            │                    │
                                                  └┬─────────▲─┘            │                    │
                                                   │         │              └────────────────────┘
                                                  3│        4│
                                                   │         │
                                                   │         │
                                                   │         │
                                                   ▼         │
                                              ┌──────────────┴───────┐
                                              │ Kafka Stream API     │
                                              │                      │
                                              │   to extract payload │
                                              │                      │
                                              └──────────────────────┘


Spark Streaming with Kafka-Connect Debezium Connector
https://suchit-g.medium.com/spark-streaming-with-kafka-connect-debezium-connector-ab9163808667 

Scala sbt intellij
https://www.youtube.com/watch?v=faCaudZNb9w
1. Create project with scala version of your spark cluster
2. Add spark dependency in sbt via mavenrepository apachespark and apache core
3. Run sbt build
4. Create your package and .scala file