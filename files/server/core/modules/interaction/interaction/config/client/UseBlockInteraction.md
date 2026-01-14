# server/core/modules/interaction/interaction/config/client/UseBlockInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/UseBlockInteraction.java`

## Types

### class `UseBlockInteraction`

```java
public class UseBlockInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BlockType blockType`
- `String blockTypeInteraction`
- `BuilderCodec<UseBlockInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `UseBlockEvent.Pre event`
- `UseBlockEvent.Post event`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `doInteraction(type, context, world, targetBlock, true)`
- **ctor** `doInteraction(type, context, world, targetBlock, false)`
- **method** `void doInteraction(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull World world, @Nonnull Vector3i targetBlock, boolean fireEvent)`  
  _static_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `get(type)`
- **ctor** `getBlockType(targetBlock)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `if(blockTypeInteraction == null)`
- **ctor** `if(fireEvent)`
- **ctor** `if(fireEvent)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `Post(type, context, targetBlock, blockType)`
- **ctor** `Pre(type, context, targetBlock, blockType)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `UseBlockInteraction()`

