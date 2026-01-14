# server/npc/interactions/SpawnNPCInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/interactions/SpawnNPCInteraction.java`

## Types

### class `SpawnNPCInteraction`

```java
public class SpawnNPCInteraction extends SimpleBlockInteraction /* */
```

### class `SpawnData`

```java
final class SpawnData extends Record
```

#### Fields

- `CommandBuffer<EntityStore> commandBuffer`
- `Vector3d position`  
  _final_
- `Vector3f rotation`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `getCommandBuffer()`
- **method** `int hashCode()`  
  _final_
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Vector3d position()`  
  _public_
- **method** `Vector3f rotation()`  
  _public_
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `private SpawnData(@Nonnull Vector3d position, @Nonnull Vector3f rotation)`
- **method** `String toString()`  
  _final_

