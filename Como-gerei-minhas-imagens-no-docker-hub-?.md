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
- o recho `/kafka-object-producer` é para indicar o nome da imagem, nesse caso deixei o nome do projeto mesmo
- o trecho `:1.0.0` server para especificar a versão da imagem
-o . no final do comando é pra indicar que o dockerfile está na mesma pasta em que o terminal está aberto