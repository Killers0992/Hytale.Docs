# builtin/adventure/farming/interactions/UseCaptureCrateInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/interactions/UseCaptureCrateInteraction.java`

## Types

### class `UseCaptureCrateInteraction`

```java
public class UseCaptureCrateInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `String[] acceptedNpcGroupIds`  
  _protected_
- `int[] acceptedNpcGroupIndexes`  
  _protected_
- `byte activeHotbarSlot`
- `byte activeHotbarSlot`
- `int assetIdx`
- `BlockFace blockFace`
- `Ref<ChunkStore> blockRef`
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<UseCaptureCrateInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `CoopBlock coopBlockState`
- `CapturedNPCMetadata existingMeta`
- `CapturedNPCMetadata existingMeta`
- `String fullIcon`  
  _protected_
- `int i`
- `ItemStack inHandItemStack`
- `ItemStack item`
- `ItemStack item`
- `ItemStack itemWithNPC`
- `CapturedNPCMetadata meta`
- `ModelAsset modelAsset`
- `ItemStack noMetaItemStack`
- `NPCEntity npc`
- `NPCPlugin npcModule`
- `String npcName`
- `PersistentModel persistentModel`
- `LivingEntity playerEntity`
- `LivingEntity playerEntity`
- `Inventory playerInventory`
- `Inventory playerInventory`
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> playerRef`
- `BlockPosition pos`
- `int roleIndex`
- `Vector3d spawnPos`
- `Store<EntityStore> store`
- `boolean tagFound`
- `TagSetPlugin.TagSetLookup tagSetPlugin`
- `Ref<EntityStore> targetEntity`
- `WorldChunk worldChunk`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `afterDecode(captureData -> { if (captureData.acceptedNpcGroupIds != null)`
- **ctor** `build()`
- **ctor** `ensureBlockEntity(worldChunk, pos.x, pos.y, pos.z)`
- **ctor** `for(int i = 0; i < captureData.acceptedNpcGroupIds.length; i++)`
- **ctor** `for(int group : this.acceptedNpcGroupIndexes)`
- **ctor** `get(NPCGroup.class)`
- **ctor** `get()`
- **ctor** `getActiveHotbarItem()`
- **ctor** `getActiveHotbarSlot()`
- **ctor** `getActiveHotbarSlot()`
- **ctor** `getBlockComponentEntity(pos.x, pos.y, pos.z)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntity()`
- **ctor** `getFromMetadataOrDefault("CapturedEntity", CapturedNPCMetadata.CODEC)`
- **ctor** `getHeldItem()`
- **ctor** `getHeldItem()`
- **ctor** `getIndex(captureData.acceptedNpcGroupIds[i])`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getRoleIndex()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **ctor** `getTargetEntity()`
- **ctor** `if(commandBuffer == null)`
- **ctor** `if(item == null)`
- **ctor** `if(existingMeta == null)`
- **ctor** `if(targetEntity == null)`
- **ctor** `if(npc == null)`
- **ctor** `if(!tagFound)`
- **ctor** `if(persistentModel == null)`
- **ctor** `if(modelAsset != null)`
- **ctor** `if(npcName != null)`
- **ctor** `if(this.fullIcon != null)`
- **ctor** `if(item == null)`
- **ctor** `if(existingMeta == null)`
- **ctor** `if(pos == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(blockRef != null)`
- **ctor** `if(coopBlockState != null)`
- **ctor** `if(blockFace != null)`
- **method** `void interactWithBlock(@NonNullDecl World world, @NonNullDecl CommandBuffer<EntityStore> commandBuffer, @NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NullableDecl ItemStack itemInHand, @NonNullDecl Vector3i targetBlock, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `removeEntity(targetEntity, RemoveReason.REMOVE)`
- **ctor** `setFullItemIcon(this.fullIcon)`
- **ctor** `setNpcNameKey(npcName)`
- **method** `void simulateInteractWithBlock(@NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NullableDecl ItemStack itemInHand, @NonNullDecl World world, @NonNullDecl Vector3i targetBlock)`  
  _protected_
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `withMetadata(CapturedNPCMetadata.KEYED_CODEC, meta)`
- **ctor** `withMetadata(null)`

