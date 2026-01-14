# event/EventBusRegistry$EventConsumer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/event/EventBusRegistry$EventConsumer.java`

## Types

### class `EventConsumer`

```java
abstract class EventConsumer
```

#### Fields

- `AtomicInteger consumerIndex`  
  _final_
- `String consumerString`  
  _final_
- `int index`  
  _final_
- `short priority`  
  _final_
- `Metric timer`  
  _final_

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **method** `public EventConsumer(short priority, @Nonnull String consumerString)`
- **ctor** `getAndIncrement()`
- **method** `String getConsumerString()`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `short getPriority()`  
  _public_
- **method** `Metric getTimer()`  
  _public_
- **method** `new Metric()`
- **method** `String toString()`  
  _public_

