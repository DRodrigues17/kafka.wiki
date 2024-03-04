No nosso docker-compose configuramos as ferramentas que vamos usar e como iremos usar, vou explica-las aqui 

## o que é o zookeeper?
Segundo a [documentação oficial](https://zookeeper.apache.org) (traduzida por mim) :

 ZooKeeper é um serviço centralizado para manutenção de informações de configuração, nomear, fornecer sincronização distribuída e fornecer serviços de grupo. Todos esses tipos de serviço são usados de alguma forma por aplicações distribuídas. Cada vez que elas são implementadas exige muito trabalho para corrigir bugs e as condições de execução que são inevitáveis. Por conta da dificuldade de implementar esse tipo de serviço, aplicações costumam inicialmente não os implementam, oque torna essas aplicações frágeis na presença de mudanças e dificuldade na gestão. Mesmo quando feitos corretamente, diferentes implementações desses serviços levam à complexidade na gestão quando essas aplicações vão para o deploy.

Basicamente, precisamos dele para usar o Kafka, pois ele abstrai muita complexidade na hora de subir um cluster do Kafka, nos permitindo focar em implementar o sistema de mensageria com seus tópicos sem ter grandes dores de cabeça.
 
Na sua configuração dentro do docker-compose definimos qual imagem dele queremos, definimos que ele deve rodar na rede broker-Kafka e definimos as portas para seu cliente e seu tick time.

```yaml
zookeeper:
    image: confluentinc/cp-zookeeper:latest
    networks:
      - broker-kafka
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
```
## Explicando configuração Kafka: 

Aqui na configuração do Kafka, definimos qual a imagem dele que queremos, definimos que vai executar na rede broker-Kafka, definimos que depende do zookeeper e que vai executar na porta 29092 e ali nas variáveis de ambiente definimos algumas coisas do contexto do Kafka.


```yaml
kafka:
    image: confluentinc/cp-kafka:latest
    networks:
      - broker-kafka
    depends_on:
      - zookeeper
    ports:
      - "29092:29092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
```

## o que é o kafdrop?

Segundo sua [documentação oficial ](https://github.com/obsidiandynamics/kafdrop) (traduzida por mim)

Kafdrop é uma interface web para visualizar os tópicos do Kafka e navegar em grupos de consumidores. A ferramenta dispõe informação como brokers, tópicos, partições, consumidores, e te permite ver as mensagens.

No docker-compose definimos qual a imagem queremos, a rede em que o container vai executar, definimos que depende do Kafka, definimos que vai executar na porta 9000 e também passamos o valor da variável KAFKA_BROKERCONNECT pra que ele conecte no broker do kafka na porta que definimos no trecho acima.


```yaml
kafdrop:
    image: obsidiandynamics/kafdrop:latest
    networks:
      - broker-kafka
    depends_on:
      - kafka
    ports:
      - "19000:9000"
    environment:
      KAFKA_BROKERCONNECT: kafka:29092
```

## Rede dos containers : 

Uma rede no docker, segundo sua [documentação oficial ](https://docs.docker.com/network/) (traduzida por mim)

Uma rede de containers refere-se à habilidade dos containers de se conectar e se comunicar uns com os outros, ou até com cargas de trabalho que não sejam do docker. Containers têm rede habilitada por padrão, e podem fazer conexões de saída. Um container não têm informação sobre qual tipo de rede ele está conectado ou se os serviços em que ele está conectado também são cargas de trabalho do Docker ou não. Um container apenas vê a interface de rede com um endereço IP, um gateway, uma tabela de roteamento, serviços DNS, e outros detalhes de rede. è isso, a menos que o container não use nenhum driver de rede.

Na nossa rede dos containers, definimos o driver como bridge, que seria o padrão que já habilita tudo o que a documentação acima comentou.


```yaml
networks:
  broker-kafka:
    driver: bridge
```