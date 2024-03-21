### Siga o passo a passo do [guia de docker](https://github.com/DRodrigues17/guia-rapido-de-docker/wiki/Como-gerar-uma-imagem-no-docker) antes dos passos a seguir

## Utilizando minhas imagens

Para ver se as imagens que gerei estão funcionado, alterei o docker-compose do projeto, adicionando um trecho para cada imagem que gerei, no caos gerei uma para o producer e outra para o consumer:

```yaml
version: '3'

services:
  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    restart: unless-stopped
    networks:
      - broker-kafka
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000

  kafka:
    image: confluentinc/cp-kafka:latest
    restart: unless-stopped
    networks:
      - broker-kafka
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

  kafdrop:
    image: obsidiandynamics/kafdrop:latest
    restart: unless-stopped
    networks:
      - broker-kafka
    depends_on:
      - kafka
    ports:
      - "19000:9000"
    environment:
      KAFKA_BROKERCONNECT: kafka:29092

  producer:
    image: drodrigues17/kafka-object-producer:1.0.0
    networks:
      - broker-kafka
    depends_on:
      - kafka
    ports:
      - "8217:8217"  
    environment:
      KAFKA_HOST: kafka:29092
  consumer:
    image: drodrigues17/kafka-object-consumer:1.0.0
    networks:
      - broker-kafka
    depends_on:
      - kafka
      - producer
    environment:
      KAFKA_HOST: kafka:29092    
networks:
  broker-kafka:
    driver: bridge
```

Após isso executei o comando abaixo para baixar todas as imagens e gerar container a partir das imagens no arquivo:


```console
docker-compose up -d
```

Com isso, testei as requisições da maneira descrita na página [Coleção de requisições do postman](https://github.com/DRodrigues17/kafka/wiki/Coleção-de-requisições-do-postman)

## Registrando essa imagem no dockerhub

A titulo de curiosidade, para subir minhas imagens no dockerhub. 

executei `docker login` no terminal para logar no docker usando minhas credenciais já registradas no [Docker Desktop](https://www.docker.com/products/docker-desktop/).

após isso executei o seguinte comando para subir as imagens que queria, no caso executei uma vez para subir o producer e outra para o consumer:
```console
docker push drodrigues17/kafka-object-producer:1.0.0

```
agora elas estão disponíveis na minha [página no dockerhub](https://hub.docker.com/u/drodrigues17)
