## Prérequis : 
- [ ] Prévoir un port pour le SSL (9192) et demander l'ouverture des flux
- [ ] Générer les fichiers suivants sous : D:/Kafka/
  - kafka.server.keystore.jks (keystore)
  - kafka.server.cert (certificat public exporté depuis le keystore)
  - kafka.server.truststore.jks (Truststore avec certificat kafka.server.cert inscrit)


## Configuration 
`%KAFKA_HOME%\config\server.properties` en `%KAFKA_HOME%\config\server-ssl.properties`
```
listeners=PLAINTEXT://10.165.2.81:9092, SSL://10.165.2.81:9192
advertised.listeners=PLAINTEXT://10.165.2.81:9092, SSL://10.165.2.81:9192

security.inter.broker.protocol=SSL
ssl.keystore.location=D:/kafka/kafka.server.keystore.jks
ssl.keystore.password={keystore_password}
ssl.key.password={keystore_password}
ssl.truststore.location=D:/kafka/kafka.server.truststore.jks
ssl.truststore.password={truststore_password}

ssl.endpoint.identification.algorithm=
```

## Lancement 
Lancer le broker avec le nouveau fichier `server-ssl.properties`
`kafka-server-start.bat %KAFKA_HOME%\config\server-ssl.properties`

## Ecoute topic
`kafka-console-consumer.bat --bootstrap-server 10.165.2.81:9092 --from-beginning --topic`