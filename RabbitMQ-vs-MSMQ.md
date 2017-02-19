Due to [this post](http://geekswithblogs.net/BizTalkUnleashed/archive/2016/10/17/rabbitmq-vs-msmq-high-level-differences.aspx)

![](https://content.screencast.com/users/Myroslava220/folders/Jing/media/91a37b33-cf5d-4776-9cc4-e388d4dcb9e1/2017-02-19_1558.png)

According to [this post](http://mikehadlow.blogspot.co.uk/2011/04/message-queue-shootout.html)

RabbitMQ gave slightly better performance than MSMQ, but both were comprehensively out performed by ZeroMQ. If performance is your main criteria, you should definitely look at ZeroMQ.

It's worth noting that RabbitMQ and MSMQ are very different beasts. 
* **MSMQ** is a simple store-and-forward queue. It doesn't provide any messaging patterns, such as **pub/sub**, or **routing**. For anything beyond simple point-to-point messaging you'd probably want to use a service bus library such as NServiceBus or [MassTransit](https://habrahabr.ru/post/210428/) on top of MSMQ.

* ***RabbitMQ*** is a sophisticated server product that provides complex messaging patterns, **topics** and **routing** out-of-the-box. You also get centralized management and DR, something you'd have to implement yourself if you chose MSMQ.