Not always it is appropriate to use messaging queues.

For example you can get into a trouble if you need real time procedure call. If you use RabbitMQ RPC - you'll send message to some queue and hope that it will be handled as soon as it is possible.

**But What if no one application listen this queue?**

Your message will wait infinite time for handling and you will not know why you don't receive response. But if you send request to some api endpoint you will get exception if no one is listening it.

[Related post about messaging disadvantages](https://techblog.bozho.net/you-probably-dont-need-a-message-queue/)

Also there is an [article](http://mqmastery.com/2016/10/14/not-use-rabbitmq-real-time-messaging/) about using RabbitMQ for real time applications (they do not advise use it)
