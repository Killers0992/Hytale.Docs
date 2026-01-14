# event/SyncEventBusRegistry$SyncEventConsumer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/event/SyncEventBusRegistry$SyncEventConsumer.java`

## Types

### class `SyncEventConsumer`

```java
public class SyncEventConsumer extends IEvent> /* */ extends EventBusRegistry.EventConsumer /* */
```

#### Fields

- `long after`
- `long before`
- `Consumer<EventType> consumer`  
  _final_
- `Consumer<EventType> timedConsumer`  
  _final_

#### Methods / Constructors

- **ctor** `accept(t)`
- **ctor** `add(after - before)`
- **method** `Consumer<EventType> getConsumer()`  
  _protected_
- **method** `Consumer<EventType> getTimedConsumer()`  
  _public_
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **method** `public SyncEventConsumer(short priority, @Nonnull Consumer<EventType> consumer)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

