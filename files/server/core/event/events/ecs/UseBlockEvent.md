# server/core/event/events/ecs/UseBlockEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/ecs/UseBlockEvent.java`

## Types

### class `UseBlockEvent`

```java
abstract class UseBlockEvent extends EcsEvent /* */
```

#### Fields

- `BlockType blockType`  
  _final_
- `boolean cancelled`  
  _private_
- `InteractionContext context`  
  _final_
- `InteractionType interactionType`  
  _final_
- `Vector3i targetBlock`  
  _final_

#### Methods / Constructors

- **method** `BlockType getBlockType()`  
  _public_
- **method** `InteractionContext getContext()`  
  _public_
- **method** `InteractionType getInteractionType()`  
  _public_
- **method** `Vector3i getTargetBlock()`  
  _public_
- **method** `boolean isCancelled()`  
  _public_
- **method** `public Post(@Nonnull InteractionType interactionType, @Nonnull InteractionContext context, @Nonnull Vector3i targetBlock, @Nonnull BlockType blockType)`
- **method** `public Pre(@Nonnull InteractionType interactionType, @Nonnull InteractionContext context, @Nonnull Vector3i targetBlock, @Nonnull BlockType blockType)`
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **ctor** `super(interactionType, context, targetBlock, blockType)`
- **ctor** `super(interactionType, context, targetBlock, blockType)`
- **method** `public UseBlockEvent(@Nonnull InteractionType interactionType, @Nonnull InteractionContext context, @Nonnull Vector3i targetBlock, @Nonnull BlockType blockType)`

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

### class `Post`

```java
final class Post extends UseBlockEvent /* */
```

#### Methods / Constructors

- **method** `public Post(@Nonnull InteractionType interactionType, @Nonnull InteractionContext context, @Nonnull Vector3i targetBlock, @Nonnull BlockType blockType)`
- **ctor** `super(interactionType, context, targetBlock, blockType)`

