# event/AsyncEventBusRegistry$AsyncEventConsumer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/event/AsyncEventBusRegistry$AsyncEventConsumer.java`

## Types

### class `AsyncEventConsumer`

```java
public class AsyncEventConsumer extends IAsyncEvent> /* */ extends EventBusRegistry.EventConsumer /* */
```

#### Fields

- `long before`
- `CompletableFuture<EventType>> function`
- `CompletableFuture<EventType>> timedFunction`

#### Methods / Constructors

- **method** `public AsyncEventConsumer(short priority, @Nonnull String consumerString, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `CompletableFuture<EventType>> getFunction()`
- **method** `CompletableFuture<EventType>> getTimedFunction()`
- **ctor** `nanoTime()`
- **ctor** `super(priority, consumerString)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

