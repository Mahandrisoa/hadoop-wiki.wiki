## Installation Kafka
- Extraire Kafka vers `c:\Kafka` sur les serveur kafka et connect. 
- Extraire les packages zookeeper dans `c:\zookeeper`
- Ajouter les variables d'environnement `kafka_home` et `zookeeper_home` (ne pas oublier d'inclure `bin\windows` dans `path`
- Serveur connect, extraire les plugins debezium vers `C:\Kafka\libs`
- Récupérer les bons fichier de configuration :
  - server.properties 
  - zookeeper.properties
  - connect-distributed.properties
  - connector.properties
- Créer les répertoires de logs `D:\Kafka`

## Lancement du Zookeeper et du Kafka
Configuration de zookeeper 
Configuration du ou des brokers Kafka

- Lancer zookeeper avec `zookeeper-server-start.bat %KAFKA_HOME%\config\zookeeper.properties`
- Lancer Kafka avec  `kafka-server-start.bat %KAFKA_HOME%\config\server.properties`


-----------------------------
## Lancement du connecteur 
Depuis les serveur zookeeper et broker kafka : 
- s'assurer que zookeeper, les brokers sont lancés 

Depuis le serveur `rea-vmnt120app` : 

- Lancer le connecteur avec la commande `connect-distributed.bat %KAFKA_HOME%\config\connect-distributed.properties %KAFKA_HOME%\config\connector.properties` 

- s'assurer que les configurations sont correctes et pointent sur les bons serveurs sql: `register-sqlserver.json`

- Vérifier si le connecteur a été créer http://rea-vmnt120app:8083/connecteurs
si ce n'est pas le cas, le créer avec le fichier `%KAFKA_HOME%\config\register-sqlserver.json`
![image.png](/.attachments/image-67d6d7a7-b638-4b0e-8b4d-903547cbbbec.png)  


### Utilitaires 
`kafka-topics.bat --list --bootstrap-server 10.165.2.81:9092,10.3.36.76:9092`
`kafka-topics.bat --list --bootstrap-server 10.165.2.81:9092`
`kafka-topics.bat --list --bootstrap-server 10.3.36.76:9092`
