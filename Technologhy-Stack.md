# Technologhy Stack

## Technologis
* [.NET Core](https://dotnet.github.io/)
* [.NET Framework](https://en.wikipedia.org/wiki/.NET_Framework)
* [WCF](https://msdn.microsoft.com/en-us/library/ms735119(v=vs.90).aspx)
* [WCF Core](https://github.com/dotnet/wcf)
* [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)
* [RabbitMQ](https://www.rabbitmq.com/)
* [NUnit](https://www.nunit.org/)
* [NLog](http://nlog-project.org/)
* [Autofac](https://autofac.org/)

## .NET Core
That is the base of our application. Entire models base with .net core.

## .NET Framework
Some parts .net core can't cover so we use classic .net 
* like server side SOA WCF
* WPF GUI (that is because UWP doesn't work with .net RabbitMQ client)

## WCF
Servers side Services (.net core WCF doesn't implement such feature).

## WCF Core
Client side clients.

## Entity Framework Core
Server side communication with Data base (obviously MSSQL Server), server side and client side cache (SQL Compact or SQLite up to us)

## RabbitMQ
That is dirrect messaging between clients (send messages to users, groups, quiz etc.)

Our investigations:
> [Messaging Queues](https://github.com/CrazyCouple/TActive/wiki/Messaging-queues)
>> [RabbitMQ Concepts](https://github.com/CrazyCouple/TActive/wiki/RabbitMQ)

>> [RabbitMQ vs MSMQ](https://github.com/CrazyCouple/TActive/wiki/RabbitMQ-vs-MSMQ)

## NUnit
Well tests! Unit tests =)

## NLog
Of cource logging.

## Autofac
We will use it as it should be!