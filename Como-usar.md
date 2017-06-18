## Como instanciar o framework

Este teste assume que o RabbitMQ está instalado e rodando na máquina local na porta 5672

1. Abra três terminais de comando e roda um cliente em cada um deles

    * **clientConsumerSimple** vai receber as mensagens do **clientProducer** por uma comunicação simples

    * **clientConsumerPubSub** vai receber as mensagens do **clientProducer** por comunicações do tipo publish e subscribe

    * **clientProducer** vai mandar mensagens para os consumidores


2. Crie a fila de comunicação ao rodar o **clientConsumer** que você deseja

3. Com isso insira as mensagens executando o **clientProducer** e a fila de comunicação com o mesmo nome da criada no passo anterior, para que o consumer possa receber a mensagem

***
#### Licença do framework
***

A licença GNU recebe esta abreviação, porque foi criada pelo projeto GNU, ela é mais comumente chamada de GPL e possui três versões no nosso caso estamos usando a versão 3 dela, cada versão tenta aclarar questões ficam ambíguas e que permitiam diferentes interpretações. 

Todo código ou projeto que for lançado com a licença GPL irá continuar para sempre com a licença e ainda que receba alterações e for distribuído, ele continuará como GPL. Isto significa que o Copyrigth, a licença que escolhi para os meus direitos, deverão ser mantidos por qualquer outro que fizer modificações no conteúdo.
