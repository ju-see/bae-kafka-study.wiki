# kafka-docker compose

use [wurstmeister/kafka](https://hub.docker.com/r/wurstmeister/kafka/)
```docker
$ docker pull wurstmeister/kafka
```

## run
```
$ docker-compose -f docker-compose-single-broker.yml up
```
별도의 yml을 만들었다면 `docker-compose-single-broker.yml`에 해당 yml 파일 이름을 넣고 명령어 실행

# kafka

## make topic
```docker
$ ./bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic bae-topic
```

**주요 option**

| option | description |
| --- | --- |
| --zookeeper | zookeeper info (`localhost:2181`) | 
| --replication-factor | replication factor (`1`) | 
| --partitions | partition (`1`) |
| --topic | topic name(`bae-topic`) | 

**topic 정보 출력**
```docker
$ ./bin/kafka-topics.sh --zookeeper localhost:2181 --topic bae-topic --describe
```

## add producer
```docker
$ ./bin/kafka-console-producer.sh --broker-list localhost:2181 --topic bae-topic
```

## add consumer
```docker
$ ./bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic bae-topic --from-beginning
```