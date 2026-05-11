## Reflection

### 1a. AMQP

- Advanced Message Queuing Protocol.
- a protocol used for communication application through a message broker.
- instead of one program directly caling another program, the publisher would just send a message to the broker first.
- the broker stores,routes, and delivers the message to the supposed subscriber.
- AMQP is used by the publisher and subscriber to communicate through RabbitMQ.

### 1b. guest:guest@localhost:5672

- Contains login information and adress of the rabbitMQ broker.
- the first guest is the username that is used to log in RabbitMQ.
- the second guest is the password of that username.
- localhost means the broker is running on the same computer as the publisher or subscriber program
- 5672 is the port used by RabbitMQ for AMQP connections.

### Simulation slow subscriber

![Simulation slow subscriber](./SlowSubscriber.png)

![Simulation slow subscriber](./SlowSubscriber2.png)

### Reflection and Running at least three subscribers

![Reflection and Running at least three
subscribers](./Reflection1.png)

![Reflection and Running at least three
subscribers](./Reflection2.png)

with fewer subscribers, messages stayed in the queue longer because fewer consumers were processing them.

With 4 subscribers, RabbitMQ can distribute the messages to more consumer programs.

messages are consumed faster, so the queue does not stay full for as long.

When the publisher sends user_created events,RabbitMQ distributes those messages among the active subscribers.

The message processing is being shared by the subscribers.
