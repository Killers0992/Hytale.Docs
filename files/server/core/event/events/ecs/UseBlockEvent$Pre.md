# server/core/event/events/ecs/UseBlockEvent$Pre.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/ecs/UseBlockEvent$Pre.java`

## Types

### class `Pre`

```java
final class Pre extends UseBlockEvent /* */ implements ICancellableEcsEvent /* */ implements ICancellableEcsEvent /* */
```

#### Fields

- `boolean cancelled`  
  _private_

#### Methods / Constructors

- **method** `boolean isCancelled()`  
  _public_
- **method** `public Pre(@Nonnull InteractionType interactionType, @Nonnull InteractionContext context, @Nonnull Vector3i targetBlock, @Nonnull BlockType blockType)`
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **ctor** `super(interactionType, context, targetBlock, blockType)`

