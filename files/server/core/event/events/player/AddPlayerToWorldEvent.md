# server/core/event/events/player/AddPlayerToWorldEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/player/AddPlayerToWorldEvent.java`

## Types

### class `AddPlayerToWorldEvent`

```java
public class AddPlayerToWorldEvent implements IEvent<String> /* */
```

#### Fields

- `boolean broadcastJoinMessage`  
  _private_
- `Holder<EntityStore> holder`  
  _final_
- `World world`  
  _final_

#### Methods / Constructors

- **method** `public AddPlayerToWorldEvent(@Nonnull Holder<EntityStore> holder, @Nonnull World world)`
- **method** `Holder<EntityStore> getHolder()`  
  _public_
- **method** `World getWorld()`  
  _public_
- **method** `void setBroadcastJoinMessage(boolean broadcastJoinMessage)`  
  _public_
- **method** `boolean shouldBroadcastJoinMessage()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

