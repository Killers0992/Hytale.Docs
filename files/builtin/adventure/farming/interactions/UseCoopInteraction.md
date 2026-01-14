# builtin/adventure/farming/interactions/UseCoopInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/interactions/UseCoopInteraction.java`

## Types

### class `UseCoopInteraction`

```java
public class UseCoopInteraction extends SimpleBlockInteraction
```

#### Fields

- `Ref<ChunkStore> blockRef`
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<UseCoopInteraction> CODEC`  
  _final_
- `CoopBlock coopBlockState`
- `BlockType currentBlockType`
- `LivingEntity playerEntity`
- `CombinedItemContainer playerInventoryContainer`
- `Ref<EntityStore> playerRef`
- `WorldChunk worldChunk`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `ensureBlockEntity(worldChunk, targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getBlockType(targetBlock)`
- **ctor** `getCombinedHotbarFirst()`
- **ctor** `getEntity()`
- **ctor** `getStore()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `if(worldChunk == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(coopBlockState == null)`
- **ctor** `if(playerEntity == null)`
- **ctor** `if(playerInventoryContainer == null)`
- **method** `void interactWithBlock(@NonNullDecl World world, @NonNullDecl CommandBuffer<EntityStore> commandBuffer, @NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NullableDecl ItemStack itemInHand, @NonNullDecl Vector3i targetBlock, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void simulateInteractWithBlock(@NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NullableDecl ItemStack itemInHand, @NonNullDecl World world, @NonNullDecl Vector3i targetBlock)`  
  _protected_

