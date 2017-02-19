### RabbitMQ is a high performance message broker, built in Erlang, which implements the AMQP protocol.

![](https://content.screencast.com/users/Myroslava220/folders/Jing/media/bce6ecb3-5470-46c7-aefc-0003d8150999/2017-02-19_1421.png)

### AMQP Concepts

AMQP has a bunch of concepts which can be good to be familiar to.

**Queue**
A queue is a buffer that stores messages, for clients to retrieve. A queue is bound to one or more exchanges, optionally with a routing key. A queue may have one or many consumers.

**Message**
A message is what's transported between the publisher and the consumer, it's essentially a byte array with some headers on top.

**Exchange**
Receives messages from producers and pushes them to queues or other exchanges depending on rules defined by the exchange type. In order to receive messages, a queue needs to be bound to at least one exchange.

**Binding**
AMQP allows you to very granularly route your messages between incoming exchanges and outgoing queues. A binding is a link between a queue and an exchange. A binding is what determinants to which queues a message arriving to an exchange should be routed, it may be to zero or many. How a message is routed depends on which kind of exchange the message was destined for and the "routing key".
The "default exchange"
The default exchange has no name, but there's a default binding which says that the message will arrive at a queue with the same name as the "routing key".

**Routing key**
As part of the header of every message there's a key called the "routing key" which can be used to route the message.

_**Types of exchanges:**_

**Direct:** A direct exchange delivers messages to queues based on a message routing key. In a direct exchange, the message are routed to the queues whose binding key exactly matches the routing key of the message. If the queue is bound to the exchange with the binding key pdfprocess, a message published to the exchange with a routing key pdfprocess will be routed to that queue.

**Fanout:** A fanout exchange routes messages to all of the queues that are bound to it.

**Topic:** The topic exchange does a wildcard match between the routing key and the routing pattern specified in the binding.

**Headers:** Headers exchanges use the message header attributes for routing.

### Resources
There's a lot of good resources for RabbitMQ related stuff, here is a small collection:
* [RabbitMQ for beginners](https://www.cloudamqp.com/docs/index.html)
* [RabbitMQ's offical Get Started guide](http://www.rabbitmq.com/getstarted.html)
* [Mass Transit - A Service Bus Implementation for .NET with RabbitMQ support](http://masstransit-project.com/)
* [EasyNetQ](https://github.com/EasyNetQ/EasyNetQ/wiki)