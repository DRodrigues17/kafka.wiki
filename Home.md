## Oque é o apache kafka

O apache kafka é um sistema de mensageria orientado a eventos, amplamente utilizado para a comunicação entre micro serviços de forma assíncrona


### Entendendo o problema

![image](https://github.com/DRodrigues17/kafka/assets/91800053/381d1cbc-d526-4427-bcd8-9294fbdc4d83)

veja na imagem abaixo que temos micro serviços executando em paralelo, onde os 2 serviços representados por retângulos vermelhos são API com endpoints que recebem informações via frontend, a partir disso eles enviam por meio de protocolo http o dado recebido com algum tratamento para os serviços representados pelos retângulos azuis, esses por sua vez salvam no banco.

Esse fluxo funciona, porem tem o problema de que uma vez a comunicação sendo síncrona, se os serviços representados pelos retângulos azuis saírem do ar, os serviços representados pelos retângulos vermelhos podem acabar saindo do ar também ao tentar se comunicar. 

### Entendendo solução

![image](https://github.com/DRodrigues17/kafka/assets/91800053/de7b2c7c-5738-4081-acf1-a1f7476b5cb5)


Com o Kafka na jogada, a comunicação entre os serviços vira assíncrona e uma vez ele estando funcionando, os serviços que recebem informação podem enviar 
informações a vontade para o Kafka sem se preocuparem com o estado dos serviços que recebem informações, a mesma regra para os serviços que consomem informação do Kafka, eles vão apenas receber as informações que forem enviadas para o Kafka, sem se preocuparem com quem enviou ou em qual estado se encontra.


