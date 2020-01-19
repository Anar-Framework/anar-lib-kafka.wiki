To create producer, first, autowire `AnarProducer`

```java

@Autowired
private AnarProducer<MyClass> anarProducer;

```

than send your message to a topic with `produce()`

```java

anarProducer.produce(topic, myObj);

```