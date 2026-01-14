# server/core/event/events/player/PlayerMouseButtonEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/player/PlayerMouseButtonEvent.java`

## Types

### class `PlayerMouseButtonEvent`

```java
public class PlayerMouseButtonEvent extends PlayerEvent<Void> /* */ implements ICancellable /* */ implements ICancellable /* */
```

#### Fields

- `boolean cancelled`  
  _private_
- `long clientUseTime`  
  _final_
- `Item itemInHand`  
  _final_
- `MouseButtonEvent mouseButton`  
  _final_
- `PlayerRef playerRef`  
  _final_
- `Vector2f screenPoint`  
  _final_
- `Vector3i targetBlock`  
  _final_
- `Entity targetEntity`  
  _final_

#### Methods / Constructors

- **method** `long getClientUseTime()`  
  _public_
- **method** `Item getItemInHand()`  
  _public_
- **method** `MouseButtonEvent getMouseButton()`  
  _public_
- **method** `PlayerRef getPlayerRefComponent()`  
  _public_
- **method** `Vector2f getScreenPoint()`  
  _public_
- **method** `Vector3i getTargetBlock()`  
  _public_
- **method** `Entity getTargetEntity()`  
  _public_
- **method** `boolean isCancelled()`  
  _public_
- **method** `public PlayerMouseButtonEvent(@Nonnull Ref<EntityStore> ref, @Nonnull Player player, @Nonnull PlayerRef playerRefComponent, long clientUseTime, @Nonnull Item itemInHand, @Nonnull Vector3i targetBlock, @Nonnull Entity targetEntity, @Nonnull Vector2f screenPoint, @Nonnull MouseButtonEvent mouseButton)`
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **ctor** `super(ref, player)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

