# server/core/event/events/player/PlayerMouseMotionEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/player/PlayerMouseMotionEvent.java`

## Types

### class `PlayerMouseMotionEvent`

```java
public class PlayerMouseMotionEvent extends PlayerEvent<Void> /* */ implements ICancellable
```

#### Fields

- `boolean cancelled`  
  _private_
- `long clientUseTime`  
  _final_
- `Item itemInHand`  
  _final_
- `MouseMotionEvent mouseMotion`  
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
- **method** `MouseMotionEvent getMouseMotion()`  
  _public_
- **method** `Vector2f getScreenPoint()`  
  _public_
- **method** `Vector3i getTargetBlock()`  
  _public_
- **method** `Entity getTargetEntity()`  
  _public_
- **method** `boolean isCancelled()`  
  _public_
- **method** `public PlayerMouseMotionEvent(@Nonnull Ref<EntityStore> ref, @Nonnull Player player, long clientUseTime, Item itemInHand, Vector3i targetBlock, Entity targetEntity, Vector2f screenPoint, MouseMotionEvent mouseMotion)`
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **ctor** `super(ref, player)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

