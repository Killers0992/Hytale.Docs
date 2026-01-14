# server/core/modules/interaction/BlockPlaceUtils.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/BlockPlaceUtils.java`

## Types

### class `BlockPlaceUtils`

```java
public class BlockPlaceUtils
```

#### Fields

- `BlockComponentChunk blockComponentChunk`
- `int blockIndexInChunk`
- `Ref<ChunkStore> blockRef`
- `BlockState blockState`
- `BlockState blockState`
- `BlockType blockType`
- `BlockType blockTypeAsset`
- `BsonValue bsonValue`
- `ChunkColumn chunkColumnComponent`
- `long chunkIndex`
- `BsonDocument document`
- `String dropListId`
- `int dropQuantity`
- `Environment environment`
- `int environmentId`
- `PlaceBlockEvent event`
- `BlockType existingBlock`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `BlockGathering gathering`
- `BlockBoundingBoxes hitBoxType`
- `ItemContainer hotbar`
- `boolean isAdventure`
- `boolean isAdventure`
- `boolean isAdventureMode`
- `String itemId`
- `ItemStackTransaction itemStackTransaction`
- `HytaleLogger LOGGER`  
  _final_
- `Message MESSAGE_MODULES_INTERACTION_BUILD_FORBIDDEN`  
  _final_
- `Message MESSAGE_MODULES_INTERACTION_FAILED_ADD_BACK_AFTER_FAILED_PLACE`  
  _final_
- `Message MESSAGE_MODULES_INTERACTION_FAILED_CHECK`  
  _final_
- `Message MESSAGE_MODULES_INTERACTION_FAILED_CHECK_BLOCK`  
  _final_
- `Message MESSAGE_MODULES_INTERACTION_FAILED_CHECK_EMPTY`  
  _final_
- `Message MESSAGE_MODULES_INTERACTION_FAILED_CHECK_UNKNOWN`  
  _final_
- `BsonDocument metadata`
- `int placeBlockSettings`
- `PlacedByBlockState placedByBlockState`
- `PlacedByInteractionComponent placedByInteractionComponent`
- `BlockPlacementSettings placementSettings`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `boolean positionIsDifferent`
- `PrefabBuffer prefabBuffer`
- `PrefabBuffer.PrefabBufferAccessor prefabBufferAccessor`
- `PrefabListAsset prefabListAsset`
- `String prefabListAssetId`
- `Path randomPrefab`
- `int rotationIndex`
- `Ref<ChunkStore> sectionRef`
- `int setBlockSettings`
- `SoftBlockDropType softGathering`
- `Store<EntityStore> store`
- `boolean success`
- `BlockChunk targetBlockChunkComponent`
- `Vector3i targetBlockPosition`
- `BlockSection targetBlockSection`
- `Ref<ChunkStore> targetChunkReference`
- `RotationTuple targetRotation`
- `ItemStackSlotTransaction transaction`
- `ItemStackSlotTransaction transaction`
- `return true`
- `return true`
- `return true`
- `return true`
- `UUIDComponent uuidComponent`
- `World world`
- `WorldChunk worldChunkComponent`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **ctor** `addItemStack(itemStack)`
- **ctor** `asDocument()`
- **ctor** `breakAndDropReplacedBlock(blockPosition, worldChunkComponent, chunkReference, ref, chunkStore, entityStore)`
- **method** `void breakAndDropReplacedBlock(@Nonnull Vector3i blockPosition, @Nonnull WorldChunk worldChunkComponent, @Nonnull Ref<ChunkStore> chunkReference, @Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<ChunkStore> chunkStore, @Nonnull ComponentAccessor<EntityStore> entityStore)`  
  _static_
- **method** `boolean canPlaceBlock(@Nonnull BlockType blockType, @Nonnull String placedBlockTypeKey)`  
  _static_
- **ctor** `catch(Exception e)`
- **ctor** `forEnclosingClass()`
- **ctor** `get("BlockState")`
- **ctor** `getAsset(blockTypeKey)`
- **ctor** `getAsset(prefabListAssetId)`
- **ctor** `getAsset(environmentId)`
- **ctor** `getAsset(blockTypeKey)`
- **ctor** `getBlockComponentChunk()`
- **ctor** `getBlockKey()`
- **ctor** `getBlockType(blockPosition)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getDropListId()`
- **ctor** `getEntityReference(blockIndexInChunk)`
- **ctor** `getEnvironment(blockPosition)`
- **ctor** `getGathering()`
- **ctor** `getHotbar()`
- **ctor** `getItemId()`
- **ctor** `getMetadata()`
- **ctor** `getOutput()`
- **ctor** `getPlacementSettings()`
- **ctor** `getPrefabListAssetId()`
- **ctor** `getRandomPrefab()`
- **ctor** `getRotation()`
- **ctor** `getSoft()`
- **ctor** `getState(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **ctor** `getWorld()`
- **ctor** `getWorldConfig()`
- **ctor** `if(positionIsDifferent)`
- **ctor** `if(positionIsDifferent)`
- **ctor** `if(isAdventureMode && removeItemInHand)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(blockTypeAsset != null)`
- **ctor** `if(worldChunkComponent == null)`
- **ctor** `if(success)`
- **ctor** `if(inventory != null && itemStack != null && isAdventure)`
- **ctor** `if(blockState != null)`
- **ctor** `if(blockTypeKey == null)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(prefabListAsset == null)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(randomPrefab == null)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(isAdventure)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(hitBoxType != null)`
- **ctor** `if(blockState instanceof PlacedByBlockState)`
- **ctor** `if(blockRef != null)`
- **ctor** `if(existingBlock != null)`
- **ctor** `if(gathering != null)`
- **ctor** `if(softGathering != null)`
- **ctor** `index()`
- **ctor** `indexBlockInColumn(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `indexChunkFromBlock(targetBlockPosition.x, targetBlockPosition.z)`
- **ctor** `isSameChunk(targetBlockPosition.x, targetBlockPosition.z, blockPosition.x, blockPosition.z)`
- **ctor** `loadBuffer(randomPrefab)`
- **ctor** `markDeco(chunkStore, sectionRef, blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `newAccess()`
- **ctor** `onPlaceBlockFailure(itemStack, inventory, activeSlot, playerComponent, targetBlockSection, targetBlockPosition)`
- **method** `void onPlaceBlockFailure(@Nullable ItemStack itemStack, @Nullable Inventory inventory, byte activeSlot, @Nullable Player playerComponent, @Nonnull BlockSection blockSection, @Nonnull Vector3i blockPosition)`  
  _static_
- **ctor** `onPlaceBlockSuccess(itemStack, worldChunkComponent, targetBlockPosition)`
- **method** `void onPlaceBlockSuccess(@Nullable ItemStack itemStack, @Nonnull WorldChunk worldChunkComponent, @Nonnull Vector3i blockPosition)`  
  _static_
- **method** `void placeBlock(@Nonnull Ref<EntityStore> ref, @Nonnull ItemStack itemStack, @Nullable String blockTypeKey, @Nonnull ItemContainer itemContainer, @Nonnull Vector3i placementNormal, @Nonnull Vector3i blockPosition, @Nonnull BlockRotation blockRotation, @Nullable Inventory inventory, byte activeSlot, boolean removeItemInHand, @Nonnull Ref<ChunkStore> chunkReference, @Nonnull ComponentAccessor<ChunkStore> chunkStore, @Nonnull ComponentAccessor<EntityStore> entityStore)`  
  _static_
- **method** `new PlaceBlockEvent(itemStack, blockPosition, targetRotation)`
- **ctor** `placedBy(ref, blockTypeKey, blockState, entityStore)`
- **ctor** `release()`
- **ctor** `sendMessage(MESSAGE_MODULES_INTERACTION_FAILED_CHECK)`
- **ctor** `sendMessage(MESSAGE_MODULES_INTERACTION_FAILED_ADD_BACK_AFTER_FAILED_PLACE)`
- **ctor** `sendMessage(MESSAGE_MODULES_INTERACTION_FAILED_CHECK_BLOCK)`
- **ctor** `sendMessage(MESSAGE_MODULES_INTERACTION_FAILED_CHECK_EMPTY)`
- **ctor** `sendMessage(MESSAGE_MODULES_INTERACTION_FAILED_CHECK_UNKNOWN)`
- **ctor** `sendMessage(MESSAGE_MODULES_INTERACTION_BUILD_FORBIDDEN)`
- **ctor** `sneakyThrow(e)`
- **ctor** `translation("server.modules.interaction.failedAddBackAfterFailedPlace")`
- **ctor** `translation("server.modules.interaction.failedCheckBlock")`
- **ctor** `translation("server.modules.interaction.failedCheckEmpty")`
- **ctor** `translation("server.modules.interaction.failedCheckUnknown")`
- **ctor** `translation("server.modules.interaction.failedCheck")`
- **ctor** `translation("server.modules.interaction.buildForbidden")`
- **ctor** `tryPlaceBlock(ref, placementNormal, targetBlockPosition, blockTypeKey, targetRotation, worldChunkComponent, targetBlockChunkComponent, chunkReference, chunkStore, entityStore)`
- **method** `boolean tryPlaceBlock(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3i placementNormal, @Nonnull Vector3i blockPosition, @Nonnull String blockTypeKey, @Nonnull RotationTuple rotation, @Nonnull WorldChunk worldChunkComponent, @Nonnull BlockChunk blockChunkComponent, @Nonnull Ref<ChunkStore> chunkReference, @Nonnull ComponentAccessor<ChunkStore> chunkStore, @Nonnull ComponentAccessor<EntityStore> entityStore)`  
  _static_
- **method** `boolean validateAndPlacePrefab(@Nonnull Vector3i blockPosition, @Nonnull String prefabListAssetId, @Nullable PlayerRef playerRefComponent, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean validateBlockToPlace(@Nullable String blockTypeKey, @Nullable PlayerRef playerRefComponent)`  
  _static_

