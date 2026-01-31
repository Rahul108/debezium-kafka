`sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf`

## Add under [mysqld]:

server-id=1

log_bin = mysql-bin

binlog_format = row

binlog_row_image = FULL

gtid_mode = ON

enforce-gtid-consistency = TRUE

require_secure_transport=OFF

## For docker, enter to docker mysql container:

```
printf "[mysqld]\nserver-id=1\nlog_bin=mysql-bin\nbinlog_format=ROW\nbinlog_row_image=FULL\n" > /etc/mysql/mysql.conf.d/mysqld.cnf

printf "[mysqld]\nserver-id=1\nlog_bin=mysql-bin\nbinlog_format=row\nbinlog_row_image=FULL\ngtid_mode=ON\nenforce-gtid-consistency=TRUE\nrequire_secure_transport=OFF\n" > /etc/mysql/mysql.conf.d/mysqld.cnf

SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_format';
SHOW VARIABLES LIKE 'server_id';

docker restart <mysql-container-id>

mysql -u root
CREATE USER 'debezium'@'%' IDENTIFIED BY 'dbzpass';

GRANT SELECT, RELOAD, SHOW DATABASES, REPLICATION SLAVE, REPLICATION CLIENT ON _._ TO 'debezium'@'%';

FLUSH PRIVILEGES;

sudo systemctl restart mysql
```

### Attach Debezium Connect container to the same network:

docker network connect <mysql-network-name> debezium-connect
eg: docker network connect pol-admin-ui_app-network debezium-connect

```
curl -X POST http://localhost:8083/connectors \
-H "Content-Type: application/json" \
-d '{
"name": "mysql-connector",
"config": {
"connector.class": "io.debezium.connector.mysql.MySqlConnector",
"tasks.max": "1",
"database.hostname": "pol-admin-ui-mysql",
"database.port": "3306",
"database.user": "debezium",
"database.password": "dbzpass",
"database.server.id": "1",
"database.server.name": "mysql_kafka_server",
"database.include.list": "debezium-kafka",
"table.include.list": "debezium-kafka.news",
"database.history.kafka.bootstrap.servers": "kafka:9092",
"database.history.kafka.topic": "mysql_kafka_server.schema-changes.news",
"database.history.skip.unreachable.databases": "true",
"snapshot.locking.mode": "none"
}
}'
```

### OR

```
curl -X POST -H "Accept:application/json" -H "Content-Type:application/json" --data @connector-config.json http://localhost:8083/connectors
```

### To delete connection:

```
curl -X DELETE http://localhost:8083/connectors/mysql-connector
```

### Command to check connector status:

```
curl http://localhost:8083/connectors/mysql-connector/status
```

### OR

```
curl -s http://localhost:8083/connectors/mysql-connector/status | jq
```

### Consume change events from docker

```
docker exec -it <kafka-container-id> bash
eg: docker exec -it kafka bash
cd /usr/bin

./kafka-console-consumer --bootstrap-server localhost:9092 --topic mysql_kafka_server.debezium-kafka.<your_table> --from-beginning

eg:
./kafka-console-consumer --bootstrap-server localhost:9092 --topic dbserver2.debezium-kafka.news --from-beginning
```

### View list topic from docker:

```
docker exec -it kafka bash
cd /usr/bin/
./kafka-topics --bootstrap-server localhost:9092 --list
```

### Consume change events from local:

Since the Debezium Docker image doesn’t have Kafka CLI, easiest is to install Kafka CLI locally:

```
wget https://archive.apache.org/dist/kafka/3.7.0/kafka_2.13-3.7.0.tgz
tar -xzf kafka_2.13-3.7.0.tgz
cd kafka_2.13-3.7.0

sudo apt update
sudo apt install openjdk-11-jdk -y
```

### View List topics

```
cd ~/kafka_2.13-3.9.1
bin/kafka-topics.sh --bootstrap-server localhost:9092 --list

cd ~/kafka_2.13-3.9.1

bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
--topic mysql_kafka_server.your_database.your_table --from-beginning

bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic mysql_kafka_server.debezium-kafka.news --from-beginning
```

### If facing LEADER_NOT_AVAILABLE error

```
nano config/server.properties
set: broker.id=1
bin/kafka-server-stop.sh
bin/kafka-server-start.sh config/server.properties
```

### View change detail on kafka UI

http://localhost:8080/

### Kafka connect API

http://localhost:8083/
