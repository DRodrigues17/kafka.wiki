O kafka é um sistema de mensageria




# Como o kafka funciona ? 

![image](https://github.com/DRodrigues17/kafka/assets/91800053/b1dc8d7c-4680-4985-ad8f-9b52864823db)

na imagem acima vemos 3 entidades principais, o produtor, o tópico e os consumidores, seus respectivos papeis são:

## Tópico :
Esse seria o responsável por receber e prover as mensagens, suas partições permitem que vários consumidores leiam o tópico em paralelo, o Kafka por sua vez faria o rebalanceamento dos consumidores entre as partições, para que todos consigam ler as mensagens sem grandes problemas de processamento ou concorrência. 

### Oque é uma mensagem ?
uma mensagem é uma representação de uma unidade dado do tipo chave e valor, tal como um um json. São adicionadas ao tópico sequencialmente no final de um arquivo de log em uma das partições do tópico com offsets exclusivos, o offset seria a posição da mensagem em uma partição do tópico em que ela se encontra. Entenda o offset de uma mensagem como por exemplo, o id de um registro em um banco de dados, seria um valor único para identificar a mensagem.

## Produtor :
Esse seria responsável por enviar as mensagens para o tópico, com um produtor, podemos enviar mensagens toda vez que quisermos que um consumidor
execute uma tarefa como salvar algo no banco ou efetuar um calculo por exemplo.

## Consumidor :
Esse é responsável por consumir oque estiver no tópico, ele vai ler as mensagens enviadas por algum produtor e a partir disso executar alguma tarefa. 

É interessante notar que na imagem temos 2 tipos de consumidores, o consumidor do canto superior direito que está sozinho por assim dizer o do canto inferior direito, que seria um grupo de consumidores
- consumidor standalone ou sozinho : esse seria por exemplo, uma API que tem um único pod.
- consumidor em grupo ou consumo distribuido: esse seria por exemplo, uma API que possuí vários pods, onde o consumo está distribuído entre eles e cada um está assinado em uma partição do tópico.