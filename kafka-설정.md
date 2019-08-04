# 설정 파일 위치
```
$ vi <kafka folder>/config/server.properties
```

[producer 설정 - 공식문서](http://kafka.apache.org/documentation.html#producerconfigs)

# 토픽 관련 설정
**토픽 자동 생성 끄기**
```
# kafka
auto.create.topics.enable = false

# wurstmeister/kafka
services:
  kafka:
    environment:
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false" # add
```
**토픽 삭제 기능 on**
```
delete.topic.enable = true
```

```
$ ./bin/kafka-topics.sh --delete --zookeeper localhost:2181 --topic <topic 이름>
```