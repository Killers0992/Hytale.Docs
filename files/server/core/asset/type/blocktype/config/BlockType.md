# server/core/asset/type/blocktype/config/BlockType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/BlockType.java`

## Types

### class `BlockType`

```java
public class BlockType implements JsonAssetWithMap<String, BlockTypeAssetMap<String, BlockType>>, NetworkSerializable<BlockType> /* */
```

#### Fields

- `String[] aliases`  
  _protected_
- `BlockFaceSupport[]> ALL_SUPPORTING_FACES`
- `boolean allowsMultipleUsers`  
  _protected_
- `String ambientSoundEventId`  
  _protected_
- `int ambientSoundEventIndex`  
  _transient_
- `int[] arr`
- `BlockType>> ASSET_STORE`
- `return ASSET_STORE`
- `RotatedMountPointsArray beds`  
  _protected_
- `Bench bench`  
  _protected_
- `int biomeTintDown`  
  _protected_
- `int biomeTintEast`  
  _protected_
- `int biomeTintNorth`  
  _protected_
- `int biomeTintSouth`  
  _protected_
- `int biomeTintUp`  
  _protected_
- `int biomeTintWest`  
  _protected_
- `BlockFaceSupport[] BLOCK_FACE_SUPPORT_ALL_ARRAY`  
  _final_
- `String blockBreakingDecalId`  
  _protected_
- `Holder<ChunkStore> blockEntity`  
  _protected_
- `BlockFace blockFace`
- `BlockFace blockFace`
- `BlockFaceSupport[] blockFaceSupports`
- `BlockFaceSupport[] blockFaceSupports`
- `int blockId`
- `return blockId`
- `String blockListAssetId`  
  _protected_
- `String blockParticleSetId`  
  _protected_
- `String blockSoundSetId`  
  _protected_
- `int blockSoundSetIndex`  
  _transient_
- `BlockSupportsRequiredForType blockSupportsRequiredFor`  
  _protected_
- `String blockType`
- `BlockType blockType`
- `return blockType`
- `BlockType> blockTypeAssetMap`
- `Box boundingBox`
- `BlockType cached`
- `return cached`
- `SoftReference<BlockType> cachedPacket`  
  _transient_
- `BlockType> CODEC`
- `ConnectedBlockRuleSet connectedBlockRuleSet`  
  _protected_
- `ShadingMode cubeShadingMode`  
  _protected_
- `String customModel`  
  _protected_
- `String customModelAnimation`  
  _protected_
- `float customModelScale`  
  _protected_
- `CustomModelTexture[] customModelTexture`  
  _protected_
- `int damageToEntities`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `BlockType DEBUG_CUBE`  
  _final_
- `int DEBUG_CUBE_ID`  
  _final_
- `String DEBUG_CUBE_KEY`  
  _final_
- `BlockType DEBUG_MODEL`  
  _final_
- `int DEBUG_MODEL_ID`  
  _final_
- `String DEBUG_MODEL_KEY`  
  _final_
- `String def`
- `BlockType DEFAULT_BLOCK_TYPE`  
  _final_
- `ShaderType[] DEFAULT_SHADER_EFFECTS`  
  _final_
- `String defaultStateKey`  
  _transient_
- `DrawType drawType`  
  _protected_
- `ShaderType[] effect`  
  _protected_
- `BlockType EMPTY`  
  _final_
- `String[] EMPTY_ALIAS_LIST`  
  _final_
- `int EMPTY_ID`  
  _final_
- `String EMPTY_KEY`  
  _final_
- `FarmingData farming`  
  _protected_
- `BlockFlags flags`  
  _protected_
- `BlockFlipType flipType`  
  _protected_
- `BlockGathering gathering`  
  _protected_
- `String group`  
  _protected_
- `BlockBoundingBoxes hitboxAsset`
- `String hitboxType`  
  _protected_
- `int hitboxTypeIndex`  
  _transient_
- `Vector3f hyNormal`
- `Vector3f hyPoint`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `String id`  
  _protected_
- `boolean ignoreSupportWhenPlaced`  
  _protected_
- `int index`
- `String interactionHint`  
  _protected_
- `String interactionHitboxType`  
  _protected_
- `int interactionHitboxTypeIndex`  
  _transient_
- `Object2IntOpenHashMap<InteractionType> interactionMap`
- `String> interactions`
- `String> interactions`
- `String interactionSoundEventId`  
  _protected_
- `int interactionSoundEventIndex`  
  _transient_
- `boolean isDoor`  
  _protected_
- `boolean isLooping`  
  _protected_
- `boolean isTrigger`  
  _protected_
- `Item item`
- `String itemKey`
- `String key`
- `String key`
- `String key`
- `return key`
- `ToIntFunction<ByteBuf> KEY_DESERIALIZER`  
  _final_
- `ISectionPalette.KeySerializer KEY_SERIALIZER`  
  _final_
- `ColorLight light`  
  _protected_
- `BlockMaterial material`  
  _protected_
- `int maxSupportDistance`  
  _protected_
- `BlockMovementSettings movementSettings`  
  _protected_
- `return null`
- `return null`
- `return null`
- `Opacity opacity`  
  _protected_
- `BlockType packet`
- `return packet`
- `Color particleColor`  
  _protected_
- `ModelParticle[] particles`  
  _protected_
- `BlockPlacementSettings placementSettings`  
  _protected_
- `String prefabListAssetId`  
  _protected_
- `BlockFaceSupport[] protocolBlockFaceSupports`
- `RequiredBlockFaceSupport[] protocolSupports`
- `RailConfig railConfig`  
  _protected_
- `RandomRotation randomRotation`  
  _protected_
- `RequiredBlockFaceSupport[]> REQUIRED_BOTTOM_FACE_SUPPORT`
- `RequiredBlockFaceSupport[] requiredBlockFaceSupports`
- `boolean requiresAlphaBlending`  
  _protected_
- `RootInteraction rootInteraction`
- `BlockFace rotatedBlockFace`
- `BlockFace rotatedBlockFace`
- `BlockFaceSupport rotatedBlockFaceSupport`
- `BlockBoundingBoxes.RotatedVariantBoxes rotatedHitbox`
- `RailConfig rotatedRail`
- `return rotatedRail`
- `RailConfig[] rotatedRailConfig`  
  _protected_
- `RequiredBlockFaceSupport rotatedRequiredBlockFaceSupport`
- `RequiredBlockFaceSupport[]>[] rotatedSupport`
- `List<RequiredBlockFaceSupport>> rotatedSupport`
- `RequiredBlockFaceSupport[]> rotatedSupportArray`
- `return rotatedSupportArray`
- `BlockFaceSupport[]>[] rotatedSupporting`
- `List<BlockFaceSupport>> rotatedSupporting`
- `BlockFaceSupport[]> rotatedSupportingArray`
- `return rotatedSupportingArray`
- `RotationTuple rotation`
- `RotationTuple rotation`
- `RotationTuple rotation`
- `Rotation rotationYawPlacementOffset`  
  _protected_
- `RotatedMountPointsArray seats`  
  _protected_
- `StateData state`  
  _protected_
- `RequiredBlockFaceSupport[]> support`
- `SupportDropType supportDropType`  
  _protected_
- `BlockFaceSupport[]> supporting`
- `BlockFaceSupport[]> supportingMap`
- `RequiredBlockFaceSupport[]> supportMap`
- `RequiredBlockFaceSupport[] supports`
- `IntSet tags`
- `String TECHNICAL_BLOCK_GROUP`  
  _final_
- `BlockTextures[] texturePackets`
- `ModelTexture[] texturePackets`
- `BlockTypeTextures[] textures`  
  _protected_
- `String textureSideMask`  
  _protected_
- `return this`
- `TickProcedure tickProcedure`  
  _protected_
- `Color[] tintDown`  
  _protected_
- `Color[] tintEast`  
  _protected_
- `Color[] tintNorth`  
  _protected_
- `Color[] tintSouth`  
  _protected_
- `Color[] tintUp`  
  _protected_
- `Color[] tintWest`  
  _protected_
- `int totalWeight`
- `int totalWeight`
- `String transitionTexture`  
  _protected_
- `String[] transitionToGroups`  
  _protected_
- `String transitionToTag`  
  _protected_
- `boolean unknown`  
  _protected_
- `BlockType UNKNOWN`  
  _final_
- `BlockTextures[] UNKNOWN_BLOCK_TEXTURES`  
  _final_
- `ModelTexture[] UNKNOWN_CUSTOM_MODEL_TEXTURE`  
  _final_
- `int UNKNOWN_ID`  
  _final_
- `String UNKNOWN_KEY`  
  _final_
- `String UNKNOWN_TEXTURE`  
  _final_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `VariantRotation variantRotation`  
  _protected_

#### Methods / Constructors

- **ctor** `add(rotatedRequiredBlockFaceSupport)`
- **ctor** `add(requiredBlockFaceSupport)`
- **ctor** `add(rotatedBlockFaceSupport)`
- **ctor** `addDefinitions()`
- **method** `new BlockFlags(false, true)`
- **method** `new BlockMovementSettings()`
- **method** `new BlockType()`
- **method** `new BlockType("Debug_Model")`
- **method** `public BlockType(String id)`
- **method** `public BlockType(@Nonnull BlockType other)`
- **method** `new BlockType()`
- **method** `new BlockType(this)`
- **method** `public BlockType()`
- **ctor** `build()`
- **method** `boolean canBePlacedAsDeco()`  
  _public_
- **ctor** `clone(blockTypeKey)`
- **method** `BlockType clone(String newKey)`  
  _public_
- **ctor** `colorToARGBInt(this.tintUp[0])`
- **ctor** `colorToARGBInt(this.tintDown[0])`
- **ctor** `colorToARGBInt(this.tintNorth[0])`
- **ctor** `colorToARGBInt(this.tintSouth[0])`
- **ctor** `colorToARGBInt(this.tintWest[0])`
- **ctor** `colorToARGBInt(this.tintEast[0])`
- **ctor** `copyFrom(blockType.state)`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `for(int i = 0; i < supports.length; i++)`
- **ctor** `for(int i = 0; i < blockFaceSupports.length; i++)`
- **ctor** `for(BlockTypeTextures texture : this.textures)`
- **ctor** `for(int i = 0; i < this.textures.length; i++)`
- **ctor** `for(CustomModelTexture modelTexture : this.customModelTexture)`
- **ctor** `for(int i = 0; i < this.customModelTexture.length; i++)`
- **ctor** `for(int i = 0; i < this.transitionToGroups.length; i++)`
- **ctor** `for(int i = 0; i < this.particles.length; i++)`
- **ctor** `for(RequiredBlockFaceSupport requiredBlockFaceSupport : requiredBlockFaceSupports)`
- **ctor** `for(BlockFaceSupport blockFaceSupport : blockFaceSupports)`
- **ctor** `for(RailPoint p : rotatedRail.points)`
- **method** `BlockType fromString(@Nonnull String input)`  
  _static_
- **ctor** `get()`
- **ctor** `get(rotationIndex)`
- **ctor** `get(rotationIndex)`
- **ctor** `get(rotationIndex)`
- **ctor** `get(rotationIndex)`
- **method** `String getAmbientSoundEventId()`  
  _public_
- **method** `int getAmbientSoundEventIndex()`  
  _public_
- **ctor** `getAsset(input)`
- **ctor** `getAsset(itemKey)`
- **ctor** `getAsset(key)`
- **ctor** `getAsset(this.hitboxTypeIndex)`
- **method** `BlockType> getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BlockType>> getAssetStore()`
- **ctor** `getAssetStore(BlockType.class)`
- **method** `RotatedMountPointsArray getBeds()`  
  _public_
- **method** `Bench getBench()`  
  _public_
- **method** `int getBiomeTintDown()`  
  _public_
- **method** `int getBiomeTintEast()`  
  _public_
- **method** `int getBiomeTintNorth()`  
  _public_
- **method** `int getBiomeTintSouth()`  
  _public_
- **method** `int getBiomeTintUp()`  
  _public_
- **method** `int getBiomeTintWest()`  
  _public_
- **method** `String getBlockBreakingDecalId()`  
  _public_
- **method** `void getBlockCenter(int rotationIndex, @Nonnull Vector3d outCenter)`  
  _public_
- **method** `Holder<ChunkStore> getBlockEntity()`  
  _public_
- **method** `BlockType getBlockForState(@Nonnull String state)`  
  _public_
- **method** `return getBlockIdOrUnknown(blockType, "Failed to find block '%s' in chunk section!", new Object[] { blockType })`
- **method** `int getBlockIdOrUnknown(@Nonnull String blockTypeKey, String message, Object... params)`  
  _static_
- **method** `int getBlockIdOrUnknown(@Nonnull BlockTypeAssetMap<String, BlockType> assetMap, @Nonnull String blockTypeKey, String message, Object... params)`  
  _static_
- **ctor** `getBlockKeyForState("default")`
- **ctor** `getBlockKeyForState(state)`
- **method** `String getBlockKeyForState(@Nonnull String state)`  
  _public_
- **method** `String getBlockListAssetId()`  
  _public_
- **method** `String getBlockParticleSetId()`  
  _public_
- **method** `String getBlockSoundSetId()`  
  _public_
- **method** `int getBlockSoundSetIndex()`  
  _public_
- **method** `BlockSupportsRequiredForType getBlockSupportsRequiredFor()`  
  _public_
- **ctor** `getBoundingBox()`
- **method** `ConnectedBlockRuleSet getConnectedBlockRuleSet()`  
  _public_
- **ctor** `getContainerKey(Item.class)`
- **ctor** `getContainerKey(BlockType.class)`
- **method** `String getCustomModel()`  
  _public_
- **method** `String getCustomModelAnimation()`  
  _public_
- **method** `float getCustomModelScale()`  
  _public_
- **method** `CustomModelTexture[] getCustomModelTexture()`  
  _public_
- **method** `int getDamageToEntities()`  
  _public_
- **method** `AssetExtraInfo.Data getData()`  
  _public_
- **ctor** `getDefaultStateKey()`
- **method** `String getDefaultStateKey()`  
  _public_
- **method** `DrawType getDrawType()`  
  _public_
- **method** `ShaderType[] getEffect()`  
  _public_
- **ctor** `getExpandedTagIndexes()`
- **method** `FarmingData getFarming()`  
  _public_
- **method** `BlockFlags getFlags()`  
  _public_
- **method** `BlockFlipType getFlipType()`  
  _public_
- **method** `BlockGathering getGathering()`  
  _public_
- **method** `String getGroup()`  
  _public_
- **ctor** `getGroupId(this.group)`
- **ctor** `getGroupId(this.transitionToGroups[i])`
- **method** `String getHitboxType()`  
  _public_
- **method** `int getHitboxTypeIndex()`  
  _public_
- **ctor** `getId()`
- **ctor** `getId()`
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(this.ambientSoundEventId)`
- **ctor** `getIndex(this.interactionSoundEventId)`
- **ctor** `getIndex(this.hitboxType)`
- **ctor** `getIndex(this.interactionHitboxType)`
- **ctor** `getIndex(this.blockSoundSetId)`
- **ctor** `getIndex(blockTypeKey)`
- **ctor** `getIndex(blockTypeKey)`
- **method** `String getInteractionHint()`  
  _public_
- **method** `String getInteractionHitboxType()`  
  _public_
- **method** `int getInteractionHitboxTypeIndex()`  
  _public_
- **method** `String> getInteractions()`
- **method** `String getInteractionSoundEventId()`  
  _public_
- **method** `int getInteractionSoundEventIndex()`  
  _public_
- **ctor** `getItem()`
- **method** `Item getItem()`  
  _public_
- **ctor** `getKey()`
- **ctor** `getKey()`
- **method** `ColorLight getLight()`  
  _public_
- **method** `BlockMaterial getMaterial()`  
  _public_
- **method** `int getMaxSupportDistance()`  
  _public_
- **method** `BlockMovementSettings getMovementSettings()`  
  _public_
- **method** `Opacity getOpacity()`  
  _public_
- **ctor** `getOrCreateTagIndex(this.transitionToTag)`
- **method** `Color getParticleColor()`  
  _public_
- **method** `ModelParticle[] getParticles()`  
  _public_
- **method** `BlockPlacementSettings getPlacementSettings()`  
  _public_
- **method** `String getPrefabListAssetId()`  
  _public_
- **method** `RailConfig getRailConfig(int rotationIndex)`  
  _public_
- **method** `RandomRotation getRandomRotation()`  
  _public_
- **ctor** `getRootInteraction()`
- **method** `Rotation getRotationYawPlacementOffset()`  
  _public_
- **method** `RotatedMountPointsArray getSeats()`  
  _public_
- **method** `StateData getState()`  
  _public_
- **method** `String getStateForBlock(@Nonnull BlockType blockType)`  
  _public_
- **method** `String getStateForBlock(@Nonnull String blockTypeKey)`  
  _public_
- **method** `RequiredBlockFaceSupport[]> getSupport(int rotationIndex)`
- **method** `SupportDropType getSupportDropType()`  
  _public_
- **method** `BlockFaceSupport[]> getSupporting(int rotationIndex)`
- **method** `BlockTypeTextures[] getTextures()`  
  _public_
- **method** `String getTextureSideMask()`  
  _public_
- **method** `TickProcedure getTickProcedure()`  
  _public_
- **method** `Color[] getTintDown()`  
  _public_
- **method** `Color[] getTintEast()`  
  _public_
- **method** `Color[] getTintNorth()`  
  _public_
- **method** `Color[] getTintSouth()`  
  _public_
- **method** `Color[] getTintUp()`  
  _public_
- **method** `Color[] getTintWest()`  
  _public_
- **method** `String getTransitionTexture()`  
  _public_
- **method** `String[] getTransitionToGroups()`  
  _public_
- **method** `BlockType getUnknownFor(String blockTypeKey)`  
  _static_
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **method** `VariantRotation getVariantRotation()`  
  _public_
- **ctor** `getWeight()`
- **method** `boolean hasSupport()`  
  _public_
- **ctor** `if(item != null)`
- **ctor** `if(this.group != null)`
- **ctor** `if(this.support != null)`
- **ctor** `if(this.supporting != null)`
- **ctor** `if(this.effect != null && this.effect.length > 0)`
- **ctor** `if(this.textures != null && this.textures.length > 0)`
- **ctor** `if(this.customModelTexture != null && this.customModelTexture.length > 0)`
- **ctor** `if(this.customModel != null)`
- **ctor** `if(this.customModelAnimation != null)`
- **ctor** `if(this.tintUp != null && this.tintUp.length > 0)`
- **ctor** `if(this.tintDown != null && this.tintDown.length > 0)`
- **ctor** `if(this.tintNorth != null && this.tintNorth.length > 0)`
- **ctor** `if(this.tintSouth != null && this.tintSouth.length > 0)`
- **ctor** `if(this.tintWest != null && this.tintWest.length > 0)`
- **ctor** `if(this.tintEast != null && this.tintEast.length > 0)`
- **ctor** `if(this.transitionTexture != null)`
- **ctor** `if(this.transitionToGroups != null && this.transitionToGroups.length > 0)`
- **ctor** `if(this.transitionToTag != null)`
- **ctor** `if(this.gathering != null)`
- **ctor** `if(this.placementSettings != null)`
- **ctor** `if(this.particles != null && this.particles.length > 0)`
- **ctor** `if(this.state != null)`
- **ctor** `if(this.data != null)`
- **ctor** `if(tags != null)`
- **ctor** `if(this.bench != null)`
- **ctor** `if(this.connectedBlockRuleSet != null)`
- **ctor** `if(this.defaultStateKey == null)`
- **ctor** `if(rotatedSupportArray == null)`
- **ctor** `if(rotatedSupportingArray == null)`
- **ctor** `if(this.rotatedRailConfig == null)`
- **ctor** `if(rotatedRail == null)`
- **ctor** `if(this.flags.isUsable && this.interactionHint == null)`
- **ctor** `if(this.ambientSoundEventId != null)`
- **ctor** `if(this.interactionSoundEventId != null)`
- **method** `else if(this.supporting == null)`
- **ctor** `if(this.hitboxTypeIndex == Integer.MIN_VALUE)`
- **ctor** `if(this.interactionHitboxType != null)`
- **ctor** `if(this.interactionHitboxTypeIndex == Integer.MIN_VALUE)`
- **ctor** `if(this.blockSoundSetIndex == Integer.MIN_VALUE)`
- **ctor** `if(blockId == Integer.MIN_VALUE)`
- **method** `new IllegalArgumentException("Unknown key! " + blockTypeKey)`
- **method** `new IllegalStateException("Unknown hitbox: " + this.hitboxType)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `boolean isAllowsMultipleUsers()`  
  _public_
- **method** `boolean isDoor()`  
  _public_
- **method** `boolean isFullySupportive()`  
  _public_
- **method** `boolean isLooping()`  
  _public_
- **method** `boolean isState()`  
  _public_
- **method** `boolean isTrigger()`  
  _public_
- **method** `boolean isUnknown()`  
  _public_
- **ctor** `logVarargs(message, params)`
- **method** `new MatchException(null, null)`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `void processConfig()`  
  _protected_
- **method** `new RailConfig(this.railConfig)`
- **ctor** `readUTF(byteBuf)`
- **ctor** `return(this.supporting == ALL_SUPPORTING_FACES)`
- **method** `boolean shouldIgnoreSupportWhenPlaced()`  
  _public_
- **method** `new StateData("processingBench")`
- **ctor** `switch(this.blockSupportsRequiredFor)`
- **method** `new Tint()`
- **method** `new Tint(this.biomeTintUp, this.biomeTintDown, this.biomeTintSouth, this.biomeTintNorth, this.biomeTintWest, this.biomeTintEast)`
- **ctor** `toIntArray()`
- **method** `BlockType toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket(totalWeight)`
- **ctor** `toPacket(totalWeight)`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket(this)`
- **ctor** `toPacket()`
- **ctor** `toPacket(blockTypeAssetMap)`
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiableMap(new EnumMap<BlockFace, RequiredBlockFaceSupport[]>(BlockFace.class)`
- **ctor** `unmodifiableMap(interactions)`
- **method** `new Vector3f(p.point.x - 0.5F, p.point.y - 0.5F, p.point.z - 0.5F)`
- **method** `new Vector3f(p.normal.x, p.normal.y, p.normal.z)`
- **ctor** `writeUTF(buf, key)`

