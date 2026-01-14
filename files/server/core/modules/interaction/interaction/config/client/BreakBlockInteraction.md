# server/core/modules/interaction/interaction/config/client/BreakBlockInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/BreakBlockInteraction.java`

## Types

### class `BreakBlockInteraction`

```java
public class BreakBlockInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BuilderCodec<BreakBlockInteraction> CODEC`  
  _final_
- `boolean harvest`  
  _protected_
- `boolean matchTool`  
  _protected_
- `com.hypixel.hytale.protocol.BreakBlockInteraction p`
- `String toolId`  
  _protected_

#### Methods / Constructors

- **ctor** `BreakBlockInteraction()`
- **ctor** `build()`
- **ctor** `computeCurrentBlockSyncData(context)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `Interaction generatePacket()`  
  _protected_
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack heldItemStack, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `void tick0(boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

