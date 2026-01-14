# server/core/event/events/player/PlayerInteractEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/player/PlayerInteractEvent.java`

## Types

### class `PlayerInteractEvent`

```java
public class PlayerInteractEvent extends PlayerEvent<String> /* */ implements ICancellable
```

#### Fields

- `InteractionType actionType`  
  _final_
- `boolean cancelled`  
  _private_
- `long clientUseTime`  
  _final_
- `ItemStack itemInHand`  
  _final_
- `Vector3i targetBlock`  
  _final_
- `Entity targetEntity`  
  _final_
- `Ref<EntityStore> targetRef`  
  _final_

#### Methods / Constructors

- **method** `InteractionType getActionType()`  
  _public_
- **method** `long getClientUseTime()`  
  _public_
- **method** `ItemStack getItemInHand()`  
  _public_
- **method** `Vector3i getTargetBlock()`  
  _public_
- **method** `Entity getTargetEntity()`  
  _public_
- **method** `Ref<EntityStore> getTargetRef()`  
  _public_
- **method** `boolean isCancelled()`  
  _public_
- **method** `public PlayerInteractEvent(@Nonnull Ref<EntityStore> ref, @Nonnull Player player, long clientUseTime, InteractionType actionType, ItemStack itemInHand, Vector3i targetBlock, Ref<EntityStore> targetRef, Entity targetEntity)`
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **ctor** `super(ref, player)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

