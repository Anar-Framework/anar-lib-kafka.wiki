Create a class that implements `AnarConsumer` and implement methods.

```java

public class MyConsumer<MyClass> implements AnarConsumer {

@KafkaListener(topics = {myTopics}, groupId = myGroupId)
void consume (MyClass obj){

// my logic here
}
}

```