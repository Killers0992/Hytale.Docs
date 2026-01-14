# server/core/modules/time/TimeSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/time/TimeSystem.java`

## Types

### class `TimeSystem`

```java
public class TimeSystem extends TickingSystem<EntityStore> /* */
```

#### Fields

- `long nanos`
- `TimeResource> timeResourceType`

#### Methods / Constructors

- **ctor** `add(nanos, ChronoUnit.NANOS)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public TimeSystem(@Nonnull ResourceType<EntityStore, TimeResource> timeResourceType)`

