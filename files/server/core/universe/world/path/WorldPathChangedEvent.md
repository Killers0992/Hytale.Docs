# server/core/universe/world/path/WorldPathChangedEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/path/WorldPathChangedEvent.java`

## Types

### class `WorldPathChangedEvent`

```java
public class WorldPathChangedEvent implements IEvent<Void> /* */
```

#### Fields

- `WorldPath worldPath`  
  _private_

#### Methods / Constructors

- **method** `WorldPath getWorldPath()`  
  _public_
- **ctor** `requireNonNull(worldPath, "World path must not be null in an event")`
- **method** `String toString()`  
  _public_
- **method** `public WorldPathChangedEvent(WorldPath worldPath)`

