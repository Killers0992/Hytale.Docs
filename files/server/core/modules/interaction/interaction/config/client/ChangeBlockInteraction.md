# server/core/modules/interaction/interaction/config/client/ChangeBlockInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/ChangeBlockInteraction.java`

## Types

### class `ChangeBlockInteraction`

```java
public class ChangeBlockInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `String> blockTypeKeys`
- `Int2IntMap changeMapIds`  
  _protected_
- `WorldChunk chunk`
- `BuilderCodec<ChangeBlockInteraction> CODEC`  
  _final_
- `int current`
- `int current`
- `int fromId`
- `Int2IntOpenHashMap ids`
- `com.hypixel.hytale.protocol.ChangeBlockInteraction p`
- `Vector3d pos`
- `Ref<EntityStore> ref`
- `boolean requireNotBroken`  
  _protected_
- `RotationTuple resultRotation`
- `int rotationBefore`
- `int SET_BLOCK_SETTINGS`  
  _final_
- `String soundEventId`  
  _protected_
- `int soundEventIndex`  
  _transient_
- `int to`
- `int to`
- `BlockType toBlockType`
- `int toId`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `new BlockPosition(x, y, z)`
- **ctor** `build()`
- **ctor** `ChangeBlockInteraction()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `defaultReturnValue(-2147483648)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `get(current)`
- **ctor** `get(rotationBefore)`
- **ctor** `get(current)`
- **ctor** `getAsset(to)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlock(targetBlock)`
- **method** `Int2IntMap getChangeMapIds()`  
  _private_
- **ctor** `getChangeMapIds()`
- **ctor** `getEntity()`
- **ctor** `getIndex(this.soundEventId)`
- **ctor** `getIndex(fromKey)`
- **ctor** `getIndex(toKey)`
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `if(this.soundEventId != null)`
- **ctor** `if(to != Integer.MIN_VALUE)`
- **ctor** `if(this.soundEventIndex != 0)`
- **ctor** `if(this.changeMapIds == null)`
- **ctor** `if(fromId == Integer.MIN_VALUE)`
- **ctor** `if(toId == Integer.MIN_VALUE)`
- **ctor** `if(to == Integer.MIN_VALUE)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `log("Invalid BlockType: Interaction: %s, BlockType: %s", this.id, fromKey)`
- **ctor** `log("Invalid BlockType: Interaction: %s, BlockType: %s", this.id, toKey)`
- **method** `void processConfig()`  
  _protected_
- **ctor** `put(fromId, toId)`
- **ctor** `setBlock(x, y, z, to, toBlockType, rotationBefore, 0, 256)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `new Vector3d(x + 0.5D, y + 0.5D, z + 0.5D)`

