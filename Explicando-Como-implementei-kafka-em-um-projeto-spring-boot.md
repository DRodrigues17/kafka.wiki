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

Aqui configuramos o producer do Kafka, o responsável por fazer o envio das mensagens para o tópico.

Primeiro configuro o producer factory, para criar uma fábrica de producers Kafka, que vai criar os producers para enviar as mensagens. nesse método definimos servidor em que o kafka está sendo executado e suas classes de serialização. Após isso passamos o producerFactory para o kafka template, para que ele tome nossa configuração como base quando o chamarmos para enviar as mensagens.

## producer config

```java
@RequiredArgsConstructor
@Configuration
public class JsonProducerConfig {

  public final KafkaProperties properties;

  @Bean
  public ProducerFactory producerFactory() {
    var configs = new HashMap<String, Object>();
    configs.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, properties.getBootstrapServers());
    configs.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
    configs.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
    return new DefaultKafkaProducerFactory(configs, new StringSerializer(), new JsonSerializer());
  }

  @Bean
  public KafkaTemplate<String, Serializable> kafkaTemplate(ProducerFactory producerFactory) {
    return new KafkaTemplate<>(producerFactory);
  }

}
```
## kafka config

Aqui definimos as propriedades do Kafka, como os servidores em que ele está conectado.

Também aproveitei pra configurar  projeto para criar um tópico no cluster em que ele se conectar, isso claro, caso o tópico já não existir, defini o nome do tópico, o numero de replicas e de partições.

```java
@RequiredArgsConstructor
@Configuration
public class KafkaAdminConfig {

  public final KafkaProperties properties;

  @Bean
  public KafkaAdmin kafkaAdmin(){
    var configs = new HashMap<String, Object>();
    configs.put(AdminClientConfig.BOOTSTRAP_SERVERS_CONFIG, properties.getBootstrapServers());
    return  new KafkaAdmin(configs);
  }

  @Bean
  public KafkaAdmin.NewTopics topicos(){
    return new KafkaAdmin.NewTopics(
        TopicBuilder.name("object-topic")
            .partitions(2)
            .replicas(1)
            .build()
    );
  }
}
```
## Service 

Aqui é onde enviamos nossas mensagens para o tópico de fato, primeiro instanciamos o kafka template na classe para podermos fazer o envio.

Após isso, no método enviarMensagemParaTopico  chamamos o kafka template para enviar o objeto em forma de mensagem para o tópico, após isso pegamos o retorno e se não tiver erro mandamos ele exibir um log informando que a mensagem foi enviada, qual seu offset e a partição em que foi enviada.

Vale destacar que aqui temos 2 métodos para enviar a mensagem, um que vai enviar jogos e outra que vai enviar produtos, e cada um precisa ser enviado em um tópico diferente, ou em como fiz aqui, em uma partição diferente. Isso se deve ao fato de que o consumidor do tópico muito provavelmente vai esperar um objeto especifico com contrato definido, uma vez que enviemos um objeto diferente do que é esperado, isso acarretará em váris erros do lado do consumidor.

PS : As models precisam implementar a classe Serializable da própria linguagem, para que o Kafka conseguisse enviar o código para o tópico. 

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class ProducerService {

  private final KafkaTemplate<String, Serializable> kafkaTemplate;

  public void enviarMensagemParaTopico(Jogo jogo){
    kafkaTemplate.send("object-topic", 0, "", jogo).whenComplete((resultado, ex) -> {
      if (ex == null) {
        log.info("jogo '{}' enviado com sucesso na partição '{}' com o offset '{}'"
            , jogo
            , resultado.getRecordMetadata().partition()
            , resultado.getRecordMetadata().offset());
      } else {
        log.error("não foi possível enviar o jogo {}", jogo);
      }
    });

  }

  public void enviarMensagemParaTopico(Periferico periferico){
    kafkaTemplate.send("object-topic", 1, "", periferico).whenComplete((resultado, ex) -> {
      if (ex == null) {
        log.info("periférico '{}' enviado com sucesso na partição '{}' com o offset '{}'"
            , periferico
            , resultado.getRecordMetadata().partition()
            , resultado.getRecordMetadata().offset());
      } else {
        log.error("não foi possível enviar o periférico {}", periferico);
      }
    });

  }

}
```

## Consumer

A configuração do consumer não difere muito da do producer, porém aqui defini as classes de desserialização ao invés das de serialização. 

Também tive que configurar o container factory, para criar uma fábrica de contêineres de listeners Kafka, que vai criar os listeners para processar mensagens. Configuramos um RecordMessageConverter, que é usado para converter mensagens recebidas pelo consumidor. Neste caso, usamos o JsonMessageConverter é para que que as mensagens sejam convertidas de JSON para o tipo Java correspondente. 

```java
@Slf4j
@RequiredArgsConstructor
@Configuration
public class JsonConsumerConfig {


  public final KafkaProperties properties;

  @Bean
  public ConsumerFactory<String, Object> consumerFactory() {
    var configs = new HashMap<String, Object>();
    configs.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, properties.getBootstrapServers());
    configs.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
    configs.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
    return new DefaultKafkaConsumerFactory<>(configs);
  }

  @Bean
  public ConcurrentKafkaListenerContainerFactory kafkaContainerFactory(ConsumerFactory<String, Object> consumerFactory) {
    var factory = new ConcurrentKafkaListenerContainerFactory<String, Object>();
    factory.setConsumerFactory(consumerFactory);
    factory.setRecordMessageConverter(new JsonMessageConverter());
    return factory;
  }
}
```
### Listener 

Aqui anotei os 2 kafkas customizados com a anotação que criamos, mas vale citar que o segundo eu precisei definir uma partição diferente da padrão, pois o tipo que ele recebe é diferente, uma vez que um tópico receba eventos de tipos diferentes, isso pode causar uma série de erros entre seus consumidores.

```java
@Slf4j
@Component
public class kafkaListener {


  @KafkaListenerCustomizado
  public void listener(@Payload Jogo jogo) {
    log.info("jogo '{}' recebido com sucesso", jogo);
  }

  @KafkaListenerCustomizado(particoes = {@TopicPartition(topic = "object-topic", partitions = {"1"})})
  public void listener(@Payload Periferico periferico) {
    log.info("periferico '{}' recebido com sucesso", periferico);
  }

}
```
### Exception handler

Aqui apenas implementei o handler padrão do kafka para logar informações sobre qualquer erro que possa vir.

```java
@Slf4j
@Component
public class ExceptionHandler implements KafkaListenerErrorHandler {
  /**
   * Handle the error.
   *
   * @param message   the spring-messaging message.
   * @param exception the exception the listener threw, wrapped in a
   *                  {@link ListenerExecutionFailedException}.
   * @return the return value is ignored unless the annotated method has a
   * {@code @SendTo} annotation.
   */
  @Override
  public Object handleError(Message<?> message, ListenerExecutionFailedException exception) {
    log.info("erro ao tentar consumir do tópico " + message.getHeaders().get("kafka_receivedTopic"));
    log.info("payload da mensagem : " + message.getPayload());
    log.info("headers da mensagem : " + message.getHeaders());
    return null;
  }


}
```

### Anotação

Nessa interface estamos criando uma anotação para implementar a anotação padrão do kafkaListener, onde definiremos valores padrão para o container factory e o tópico do listener.

A anotação @Retention(RetentionPolicy.RUNTIME) permite sinalizar ao spring que essa anotação que estamos criando deve estar disponível em tempo de execução.

A anotação @Target(ElementType) permite sinalizar aonde essa anotação pode ser usada, nesse caso estamos usando o ElementType.METHOD para dizer que essa anotação se aplica a métodos.

A anotação @AliasFor permite definirmos qual campo da anotação queremos implementar, um exemplo é o grupo, pegamos o campo "groupId" da anotação original e definimos que se quisermos passar um novo valor para esse campo precisaremos enviar para o campo grupo. 

É valido citar que ao implementar anotações, também podemos definir valores padrões para elas.


```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@KafkaListener
public @interface KafkaListenerCustomizado {

  @AliasFor(annotation =  KafkaListener.class, attribute = "topics")
  String[] topicos() default "object-topic";

  @AliasFor(annotation =  KafkaListener.class, attribute = "containerFactory")
  String containerFactory() default "kafkaContainerFactory";

  @AliasFor(annotation =  KafkaListener.class, attribute = "groupId")
  String grupo() default "";

  @AliasFor(annotation =  KafkaListener.class, attribute = "errorHandler")
  String errorHandler() default "exceptionHandler";
  @AliasFor(annotation =  KafkaListener.class, attribute = "topicPartitions")
  TopicPartition[] particoes() default { @TopicPartition(topic = "object-topic", partitions = {"0"} )};
}
```