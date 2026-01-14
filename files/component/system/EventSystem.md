# component/system/EventSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/EventSystem.java`

## Types

### class `EventSystem`

```java
abstract class EventSystem extends EcsEvent> /* */
```

#### Fields

- `ICancellableEcsEvent cancellable`
- `Class<EventType> eventType`  
  _final_
- `return false`

#### Methods / Constructors

- **method** `protected EventSystem(@Nonnull Class<EventType> eventType)`
- **method** `Class<EventType> getEventType()`  
  _public_
- **ctor** `if(event instanceof ICancellableEcsEvent)`
- **method** `boolean shouldProcessEvent(@Nonnull EventType event)`  
  _protected_

