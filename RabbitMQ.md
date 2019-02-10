**[Some useful Docker containers](/nalcheg/wiki/wiki/Docker#some-docker-useful-containers)**
\
\
**Create exchange, queue, binding by CLI:**
```bash
/usr/local/bin/rabbitmqadmin declare exchange name="exchange.name" type="topic" durable="true"
/usr/local/bin/rabbitmqadmin declare queue name="queue.name" durable=true
/usr/local/bin/rabbitmqadmin declare binding source="exchange.name" destination="queue.name" destination_type="queue" routing_key="routing.key"
```
\
**Enable tracing:**
```bash
rabbitmqctl trace_on
rabbitmq-plugins enable rabbitmq_tracing
```