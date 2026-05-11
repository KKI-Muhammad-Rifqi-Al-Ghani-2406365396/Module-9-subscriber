## Reflection

1a. AMQP
   Advanced Message Queuing Protocol.
   a protocol used for communication application through a message broker.
   instead of one program directly caling another program, the publisher would just send a message to the broker first.
   the broker stores,routes, and delivers the message to the supposed subscriber.
   AMQP is used by the publisher and subscriber to communicate through RabbitMQ.


1b. guest:guest@localhost:5672
     Contains login information and adress of the rabbitMQ broker.
     the first guest is the username that is used to log in RabbitMQ.
     the second guest is the password of that username.
     localhost means the broker is running on the same computer as the publisher or subscriber program
     5672 is the port used by RabbitMQ for AMQP connections.

![Simulation slow subscriber](./SlowSubscriber.png)
![Simulation slow subscriber](./SlowSubscriber2.png)

With publisher at least runned 5x.
Running it 5 times sends 25 messages.
With the slowdown, RabbitMQ temporarily keeps the remaining unprocessed messages in the queue.
the queue total can be less than 25 if the subscriber has already processed some messages by the time the screenshot was taken.
This shows that RabbitMQ can store messages when the producer publishes faster than the consumer can process.