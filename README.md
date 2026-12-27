# TP3 - Kafka avec Spring Boot

## Objectifs (selon énoncé)
- Installer et exécuter Kafka avec Docker (ZooKeeper + Kafka)
- Créer un Producteur/Consommateur Kafka avec Spring Boot
- Comprendre Topics, Partitions, Consumer Groups
- Envoyer des objets Java (`Commande`) via Kafka et observer le traitement asynchrone

## Prérequis
- JDK 17+
- Docker

## Lancer Kafka avec Docker
```bash
docker run -d --name zookeeper -p 2181:2181 -e ZOOKEEPER_CLIENT_PORT=2181 confluentinc/cp-zookeeper:7.5.0

docker run -d --name kafka -p 9092:9092 ^
  -e KAFKA_BROKER_ID=1 ^
  -e KAFKA_ZOOKEEPER_CONNECT=host.docker.internal:2181 ^
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 ^
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 ^
  confluentinc/cp-kafka:7.5.0

docker start zookeeper
docker start kafka
docker ps -a
```

## Lancer l'application
```bash
mvn spring-boot:run
```
Application sur `http://localhost:8081`.

## Test (Postman / curl)
POST `http://localhost:8081/commandes`
```json
{"id":"1","produit":"PC Portable","quantite":10}
```
Réponse attendue : `Commande envoyée`

### Résultat attendu dans les logs (pour une commande)
- `Commande envoyée : Commande(id=1, produit=PC Portable, quantite=10)`
- `Serveur Stock 1: PC Portable` (ou Stock 2 selon la partition)
- `Mail envoyé pour :  PC Portable`

## Consumer Groups (démonstration)
- `StockConsumer` et `StockConsumer2` partagent le même `groupId=stock-group` => une commande est traitée par UN seul des deux (load balancing).
- `MailConsumer` utilise `groupId=mail-group` => il reçoit AUSSI chaque commande (publish/subscribe).

Envoyez deux commandes avec des ids différents pour observer la répartition entre StockConsumer et StockConsumer2.

## Structure
- `model/Commande.java`
- `config/KafkaProducerConfig.java` (topic `commandes`, 3 partitions)
- `producer/CommandeProducer.java`
- `controller/CommandeController.java`
- `consumer1/StockConsumer.java`, `consumer2/StockConsumer2.java`
- `mailconsumer/MailConsumer.java`
