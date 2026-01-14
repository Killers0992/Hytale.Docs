# server/core/event/events/player/PlayerConnectEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/player/PlayerConnectEvent.java`

## Types

### class `PlayerConnectEvent`

```java
public class PlayerConnectEvent implements IEvent<Void> /* */
```

#### Fields

- `Holder<EntityStore> holder`  
  _final_
- `PlayerRef playerRef`  
  _final_
- `World world`  
  _private_

#### Methods / Constructors

- **method** `Holder<EntityStore> getHolder()`  
  _public_
- **method** `Player getPlayer()`  
  _public_
- **method** `PlayerRef getPlayerRef()`  
  _public_
- **method** `World getWorld()`  
  _public_
- **method** `public PlayerConnectEvent(@Nonnull Holder<EntityStore> holder, @Nonnull PlayerRef playerRef, @Nullable World world)`
- **method** `void setWorld(@Nullable World world)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

