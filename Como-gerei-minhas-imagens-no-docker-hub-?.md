## buildando o projeto

Como eu executei meu projeto via IDE, isso pode acabar poluindo o build do projeto, então executei o comando abaixo para excluir a pasta build.

```gradle
./gradlew clean
```
Após isso executei o comando abaixo para buildar o projeto, assim já gerando o executável jar que preciso para gerar a imagem do docker.

```gradle
./gradlew build
```

## gerando a imagem:

Após esses passos configurei o arquivo abaixo .

```dockerfile
FROM openjdk:21
LABEL authors="drodrigues17"

ARG JAR_FILE=build/libs/*jar
COPY ${JAR_FILE} app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Explicando o dockerfile acima:

- a linha `FROM openjdk:21` serve para dizer qual a imagem necessária para gerar essa nova imagem, nesse caso é o Java que estou usando no projeto.
- a linha `LABEL authors="drodrigues17"` serve para dizer quem é o autor, nesse caso tu usaria o teu usuário.
- a linha `ARG JAR_FILE=build/libs/*jar` serve como uma variável, que nesse caso usamos para dizer de onde o docker deve pegar o arquivo jar, ele vai copiar o caminho desse jar.
- a linha `COPY ${JAR_FILE} app.jar` serve para copiar esse jar que ele encontrou na linha acima para app.jar, é como se eu renomeasse ele para app.jar.
- a linha `ENTRYPOINT ["java", "-jar", "app.jar"]` serve como um comando no terminal, seria como abrir o terminal e executar `java -jar app.jar` . Essa linha vai executar o executável gerado.

### Depois executei o comando abaixo: 

```console
docker build -t drodrigues17/kafka-object-producer:1.0.0 .
```

### explicando o comando acima:
- o trecho `docker build` serve para indicar ao docker que quero gerar uma imagem
- a flag `-t` serve para indicar que é uma imagem de minha propriedade
- o trecho `drodrigues17` serve para eu nomear o responsável pela imagem. Se você for executar esse comando precisa passar o nome do seu usuário no [dockerhub](https://hub.docker.com/)
- o trecho `/kafka-object-producer` é para indicar o nome da imagem, nesse caso deixei o nome do projeto mesmo
- o trecho `:1.0.0` server para especificar a versão da imagem
-o . no final do comando é pra indicar que o dockerfile está na mesma pasta em que o terminal está aberto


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
