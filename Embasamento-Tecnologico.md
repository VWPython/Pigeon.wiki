## Embasamento Tecnologico

As técnologias utilizadas foram a linguagem **Python** com ênfase na biblioteca **pika** e o serviço do **RabbitMQ**.

***
#### Python
***

Python é uma linguagem de programação de alto nível, interpretada, de script, imperativa, orientada a objetos, funcional, de tipagem dinâmica e forte. Foi lançada por Guido van Rossum em 1991. Atualmente possui um modelo de desenvolvimento comunitário, aberto e gerenciado pela organização sem fins lucrativos Python Software Foundation.[1]

RabbitMQ fala AMQP 0.9.1, que é um protocolo aberto de uso geral para mensagens. Há vários clientes para RabbitMQ em muitos idiomas diferentes. Neste framework usamos o **Pika**, que é o cliente Python recomendado pela equipe RabbitMQ. Para instalá-lo, você pode usar a ferramenta de gerenciamento de pacotes de pip.[2]

***
#### AMQP
***

AMQP ou “Advanced Message Queuing Protocol” é um protocolo de comunicação que permite que aplicações se comuniquem. Ele foi desenvolvido como uma alternativa aberta aos middlewares proprietários de mensageria. Dentre as características mais importantes do 
RabbitMQ é interessante citar a confiabilidade, segurança, tolerância a falhas e interoperabilidade.

Devido a essas características, como a confiabilidade e interoperabilidade entre tecnologias e plataformas, diversas empresas, como  JP Morgan, a NASA, o Google, utilizam AMQP.

Somado a isso, ele suporta diversas arquiteturas de broker, como o RabbitMQ, ActiveMQ, ZeroQ, entre outros. Nesse projeto foi o utilizado o RabbitMQ como base.


***
#### RabbitMQ
***

RabbitMQ é um message broker: aceita e encaminha mensagens. Você pode pensar sobre isso como um escritório de correios: quando você coloca o correio que deseja postar em uma caixa de publicação, você pode ter certeza de que o Sr. Postman acabará por entregar o e-mail ao destinatário. Nesta analogia, RabbitMQ é uma caixa postal, uma agência postal e um carteiro.

A principal diferença entre RabbitMQ e o escritório de correios é que ele não trata do papel, mas aceita, armazena e encaminha bolhas binárias de dados - mensagens.

RabbitMQ, e mensagens em geral, usa algum jargão: Produzir significa nada mais do que enviar.

Um programa que envia mensagens é um produtor

![produtor](https://user-images.githubusercontent.com/14116020/27263529-4cd433fa-5441-11e7-93d9-e9cb9cc5df85.png)

Uma fila é o nome de uma caixa postal que vive dentro de RabbitMQ. Embora as mensagens fluam através de RabbitMQ e suas aplicações, elas só podem ser armazenadas dentro de uma fila. Uma fila é apenas vinculada pela memória do host e limites de disco, é essencialmente um grande buffer de mensagens. Muitos produtores podem enviar mensagens que vão para uma fila, e muitos consumidores podem tentar receber dados de uma fila. É assim que representamos uma fila:

![queue](https://user-images.githubusercontent.com/14116020/27263551-c3d16ef0-5441-11e7-9e7b-6e6a24ffff20.png)

O consumo tem um significado semelhante ao recebimento. Um consumidor é um programa que principalmente espera receber mensagens

![image](https://user-images.githubusercontent.com/14116020/27263559-e3af8662-5441-11e7-86f8-c54855f5e6fa.png)

Observe que o produtor, o consumidor e o corretor não precisam residir no mesmo host; Na maioria das aplicações, eles não residem.

RabbitMQ é o agente de mensagens de código aberto mais popular presente em várias empresas grandes e pequenas.[2]

***
#### Comunicação Simples
***

![simple](https://user-images.githubusercontent.com/14116020/27462247-c93f5e0e-5795-11e7-9dc6-636de2c1088a.png)

Este tipo de comunicação é bem simples, como o nome já diz. Temos um produtor (remetente) que envia uma única mensagem que entra na fila e um consumidor (receptor) que está observando essa fila recebe a mensagem.

No diagrama acima, "P" é nosso produtor e "C" é nosso consumidor. A caixa no meio é uma fila (queue) - um buffer de mensagens que RabbitMQ mantém em nome do consumidor.

***
#### Comunicação Publish e Subscribe
***

Na arquitetura de software, publish-subscribe é um padrão de mensagens, na qual envia-se mensagens para vários consumidores.

![pubsub](https://user-images.githubusercontent.com/14116020/27462520-c02f3026-5797-11e7-9f71-fa2bd29a666c.png)

Basicamente um produtor irá publicar uma mensagem e os consumidores que queiram receber essa mensagem deve se inscrever para receber essas mensagens, nem o produtor nem o consumidor sabe da existencia do outro.

Essencialmente, as mensagens de publicadas serão transmitidas para todos os receptores que se inscreverem.

A idéia central desse modelo de mensagens é que o produtor nunca envia mensagens diretamente para uma fila como acontece na comunicação simples. Na verdade, muitas vezes o produtor nem sabe se uma mensagem será entregue a alguma fila.

Em vez disso, o produtor só pode enviar mensagens para um exchange. Um exchange por um lado, recebe mensagens de produtores e o outro lado as empurra para filas. O Exchange deve saber exatamente o que fazer com uma mensagem que recebe. Ele pode anexar em uma fila particular, pode anexar em várias filas, ou simplismente descartar. As regras para isso são definidas pelo tipo de exchange, para o nosso tipo de comunicação PUBSUB iremos usar o exchange do tipo **fanout** definida pelo RabbitMQ.

Esse tipo de comunicação é muito utilizando em alguns frameworks em javascript como Meteor que utiliza dessa comunicação para passar dados do backend para o frontend, também é usado a comunicação RPC.

***
#### Comunicação RPC
***

Chamada Remota de Procedimento (RPC, acrônimo de Remote Procedure Call) é uma tecnologia de comunicação entre processos que permite a um programa de computador chamar um procedimento em outro computador, conectado por uma rede. RPC é uma tecnologia popular para a implementação do modelo cliente-servidor de computação distribuída. [2]

Basicamente um cliente envia uma mensagem de solicitação e um servidor responde com uma mensagem de resposta. Para receber uma resposta, o cliente precisa enviar um endereço de fila de retorno de chamada ou "callback_queue" com o pedido. Va

![image](https://user-images.githubusercontent.com/14116020/27462994-10230adc-579b-11e7-801d-482f571aef4d.png)

Como funciona:

1. Quando o Cliente é iniciado, ele cria uma fila de retorno de chamada anônima exclusiva.

2. Para uma solicitação RPC, o Cliente envia uma mensagem com duas propriedades: **reply_to**, que está configurado para a fila de retorno de chamada e **correlational_id**, que é definido como um valor exclusivo para cada solicitação.

3. O pedido é enviado para uma fila **rpc_queue**.

4. O RPC worker ou servidor está aguardando pedidos nessa fila. Quando um pedido aparece, ele faz o trabalho e envia uma mensagem com o resultado de volta ao Cliente, usando a fila do campo **reply_to**.

5. O cliente aguarda dados na fila de retorno de chamada. Quando uma mensagem aparece, ele verifica a propriedade **correlational_id**. Se corresponder ao valor da solicitação, ele retorna a resposta ao aplicativo.


***
#### Referências
***

Para mais informações acesse: https://www.rabbitmq.com/

1: https://pt.wikipedia.org/wiki/Python

2: https://www.rabbitmq.com/

3: https://pt.wikipedia.org/wiki/Chamada_de_procedimento_remoto
