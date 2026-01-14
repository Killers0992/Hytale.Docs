# server/core/modules/interaction/interaction/config/client/CycleBlockGroupInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/CycleBlockGroupInteraction.java`

## Types

### class `CycleBlockGroupInteraction`

```java
public class CycleBlockGroupInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `boolean blockBreakingAllowed`
- `BlockChunk blockChunkComponent`
- `int blockIndex`
- `BlockSection blockSection`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `BuilderCodec<CycleBlockGroupInteraction> CODEC`  
  _final_
- `int currentIndex`
- `GameplayConfig gameplayConfig`
- `ItemStack heldItem`
- `int newBlockId`
- `String nextBlockKey`
- `BlockType nextBlockType`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `int rotation`
- `BlockGroup set`
- `int SET_SETTINGS`  
  _final_
- `int soundEventIndex`
- `BlockSoundSet soundSet`
- `InteractionSyncData state`
- `Store<EntityStore> store`
- `Item targetBlockItem`
- `BlockType targetBlockType`
- `WorldChunk worldChunkComponent`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `findItemGroup(targetBlockItem)`
- **ctor** `get(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getAsset(blockIndex)`
- **ctor** `getAsset(nextBlockKey)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getEntity()`
- **ctor** `getGameplayConfig()`
- **ctor** `getHeldItem()`
- **ctor** `getIndex(targetBlockItem)`
- **ctor** `getItem()`
- **ctor** `getOrDefault(BlockSoundEvent.Hit, 0)`
- **ctor** `getRotationIndex(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getState()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorldConfig()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(nextBlockType == null)`
- **ctor** `if(soundSet != null)`
- **ctor** `if(soundEventIndex != 0)`
- **ctor** `indexChunkFromBlock(targetBlock.x, targetBlock.z)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack heldItemStack, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `isBlockBreakingAllowed()`
- **ctor** `log("CycleBlockGroupInteraction requires a Player but was used for: %s", ref)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `String toString()`  
  _public_

