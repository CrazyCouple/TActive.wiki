## Summary 
### Message queuing allow applications to communicate by sending messages to each other. The message queue provide a temporary message storage when the destination program is busy or not connected.

A **message queue** is a queue of messages sent between applications. It includes a sequence of work objects that are waiting to be processed.
A **message** is the data transported between the sender and and the receiver application, it's essentially a byte array with some headers on top. 

![](https://content.screencast.com/users/Myroslava220/folders/Jing/media/5064217f-1f79-4140-a203-05187af8c54e/2017-02-19_1350.png)

A message queue provide an asynchronous communications protocol, a system that puts a message onto a message queue does not require an immediate response to continue processing. Email is probably the best example of asynchronous messaging. When an email is sent can the sender continue processing other things without an immediate response from the receiver. This way of handling messages decouple the producer from the consumer. The producer and the consumer of the message do not need to interact with the message queue at the same time.

Instead of building one large application, is it beneficial to decouple different parts of your application and only communicate between them asynchronously with messages. That way different parts of your application can evolve independently, be written in different languages and/or maintained by separated developer teams.


**For more information read [this](https://www.cloudamqp.com/blog/2014-12-03-what-is-message-queuing.html) article**