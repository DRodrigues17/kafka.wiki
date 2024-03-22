### **PS**: tanto para os producers quanto para os consumers, irei explicar a versão com json, pois é a mais completa


## Dependências e configurações

Utilizei as seguintes dependências para conseguir implementar e testar kafka no spring boot

```gradle
	implementation 'org.springframework.kafka:spring-kafka'
	testImplementation 'org.springframework.kafka:spring-kafka-test'
```

No yaml abaixo configurei a porta do projeto e depois configurei a url dos servidores do kafka

```yaml 
server:
  port: ${PORT:8317}
spring:
  kafka:
    bootstrap-servers: ${KAFKA_HOST:localhost:29092}
```

## Producers





##Consumers