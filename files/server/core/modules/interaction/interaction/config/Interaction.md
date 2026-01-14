# server/core/modules/interaction/interaction/config/Interaction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/Interaction.java`

## Types

### class `Interaction`

```java
abstract class Interaction implements Operation, JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, Interaction>>, NetworkSerializable<Interaction>
```

#### Fields

- `BuilderCodec<Interaction> ABSTRACT_CODEC`  
  _final_
- `BlockyAnimationCache.BlockyAnimation animation`
- `double animationDuration`
- `Interaction>> ASSET_STORE`
- `return ASSET_STORE`
- `int assetId`
- `Interaction> assetMap`
- `Interaction cached`
- `return cached`
- `SoftReference<Interaction> cachedPacket`  
  _transient_
- `InteractionCameraSettings camera`  
  _protected_
- `boolean cancelOnItemChange`  
  _protected_
- `InteractionChain chain`
- `InteractionChain chain`
- `int chainId`
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `Interaction> CODEC`
- `CommandBuffer<EntityStore> commandBuffer`
- `CommandBuffer<EntityStore> commandBuffer`
- `MetaRegistry<InteractionContext> CONTEXT_META_REGISTRY`  
  _final_
- `MetaKey<Damage> DAMAGE`  
  _final_
- `AssetExtraInfo.Data data`  
  _protected_
- `InteractionSyncData data`
- `InteractionSyncData data`
- `InteractionSyncData data`
- `InteractionSyncData data`
- `InteractionEffects effects`  
  _protected_
- `Ref<EntityStore> entity`
- `int entityNetworkId`
- `return false`
- `return false`
- `return false`
- `ForkedChainId forkedChainId`
- `GameMode gameMode`
- `ItemStack heldItem`
- `MetaKey<String> HIT_DETAIL`  
  _final_
- `MetaKey<Vector4d> HIT_LOCATION`  
  _final_
- `float horizontalSpeedMultiplier`  
  _protected_
- `String id`  
  _protected_
- `int index`
- `Interaction interaction`
- `int interactionId`
- `return interactionId`
- `InteractionSettings interactionSettings`
- `InteractionType interactionType`
- `Inventory inventory`
- `Item item`
- `ItemAnimation itemAnimation`
- `String itemId`
- `float maxTime`
- `MetaRegistry<Interaction> META_REGISTRY`  
  _final_
- `NetworkId networkIdComponent`
- `return null`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `int operationIndex`
- `Ref<EntityStore> owningEntityRef`
- `PlayInteractionFor packet`
- `Interaction packet`
- `return packet`
- `ItemPlayerAnimations playerAnimations`
- `String playerAnimationsId`
- `Player playerComponent`
- `PlayerRef playerPlayerRefComponent`
- `Ref<EntityStore> playerRef`
- `PlayerRef> playerRefComponentType`
- `EntityStore> playerSpatialResource`
- `Vector3d position`
- `int previousCounter`
- `int previousCounter`
- `int previousDepth`
- `int previousDepth`
- `ObjectList<Ref<EntityStore>> results`
- `InteractionRules rules`  
  _protected_
- `float runTime`  
  _protected_
- `InteractionSyncData serverData`
- `InteractionSettings> settings`
- `Float shift`
- `Float shift`
- `MetaKey<BlockPosition> TARGET_BLOCK`  
  _final_
- `MetaKey<BlockPosition> TARGET_BLOCK_RAW`  
  _final_
- `MetaKey<Ref<EntityStore>> TARGET_ENTITY`  
  _final_
- `MetaKey<Integer> TARGET_SLOT`  
  _final_
- `MetaKey<Float> TIME_SHIFT`  
  _final_
- `TransformComponent transformComponent`
- `return true`
- `boolean unknown`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `double viewDistance`  
  _protected_

#### Methods / Constructors

- **ctor** `addOperation(this)`
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **ctor** `ChainCancelledException(data.state)`
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `configurePacket(packet)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `emptyMap()`
- **method** `boolean failed(@Nonnull InteractionState state)`  
  _static_
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **ctor** `generatePacket()`
- **method** `Interaction generatePacket()`  
  _abstract_
- **ctor** `get(gameMode)`
- **ctor** `get()`
- **ctor** `getAnimationDuration(item)`
- **method** `double getAnimationDuration(@Nullable Item item)`  
  _protected_
- **ctor** `getAsset(playerAnimationsId)`
- **method** `Interaction> getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `Interaction>> getAssetStore()`
- **ctor** `getAssetStore(Interaction.class)`
- **ctor** `getBaseType()`
- **ctor** `getCallDepth()`
- **ctor** `getChain()`
- **ctor** `getChain()`
- **ctor** `getChainId()`
- **ctor** `getCommandBuffer()`
- **ctor** `getCommandBuffer()`
- **ctor** `getComponent(playerRef, playerRefComponentType)`
- **ctor** `getComponentType()`
- **method** `InteractionEffects getEffects()`  
  _public_
- **ctor** `getEntity()`
- **ctor** `getForkedChainId()`
- **ctor** `getHeldItem()`
- **method** `float getHorizontalSpeedMultiplier()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getId()`
- **ctor** `getIndex(id)`
- **ctor** `getIndex(id)`
- **ctor** `getInteractionIdOrUnknown(this.id)`
- **method** `int getInteractionIdOrUnknown(@Nullable String id)`  
  _static_
- **method** `Interaction getInteractionOrUnknown(@Nonnull String id)`  
  _static_
- **ctor** `getInteractionOrUnknown(id)`
- **ctor** `getInventory()`
- **ctor** `getMetaObject(TIME_SHIFT)`
- **ctor** `getMetaObject(TIME_SHIFT)`
- **ctor** `getNow(itemAnimation.firstPerson)`
- **ctor** `getOperationCounter()`
- **ctor** `getOperationCounter()`
- **ctor** `getOperationIndex()`
- **ctor** `getOwningEntity()`
- **ctor** `getPlayerAnimationsId()`
- **ctor** `getPosition()`
- **method** `InteractionRules getRules()`  
  _public_
- **method** `float getRunTime()`  
  _public_
- **method** `InteractionSettings> getSettings()`
- **ctor** `getSimulatedCallDepth()`
- **ctor** `getState()`
- **ctor** `getState()`
- **ctor** `getState()`
- **ctor** `getState()`
- **ctor** `getState()`
- **ctor** `getThreadLocalReferenceList()`
- **method** `double getViewDistance()`  
  _public_
- **ctor** `getWaitForDataFrom()`
- **method** `void handle(@Nonnull Ref<EntityStore> ref, boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context)`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(time < maxTime)`
- **ctor** `if(serverData.state != InteractionState.NotFinished)`
- **ctor** `if(firstRun && serverData.state == InteractionState.Finished)`
- **ctor** `if(this.data != null)`
- **ctor** `if(this.effects.itemPlayerAnimationsId != null)`
- **method** `else if(item != null)`
- **ctor** `if(interactionId == Integer.MIN_VALUE)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(interaction == null)`
- **method** `new IllegalArgumentException("Unknown key! " + id)`
- **method** `new IllegalArgumentException("Unknown interaction: " + id)`
- **method** `public Interaction(@Nonnull String id)`
- **method** `public Interaction()`
- **method** `new InteractionEffects()`
- **method** `boolean isCancelOnItemChange()`  
  _public_
- **method** `boolean isUnknown()`  
  _public_
- **ctor** `log("Missing interaction %s", id)`
- **method** `InteractionChain mapForkChain(@Nonnull InteractionContext context, @Nonnull InteractionChainData data)`  
  _public_
- **method** `new MatchException(null, null)`
- **method** `new MetaRegistry()`
- **method** `new MetaRegistry()`
- **method** `boolean needsRemoteSync(@Nullable String id)`  
  _static_
- **ctor** `needsRemoteSync()`
- **method** `boolean needsRemoteSync()`  
  _abstract_
- **ctor** `next()`
- **method** `new PlayInteractionFor(entityNetworkId, chainId, forkedChainId, operationIndex, assetId, itemId, interactionType, cancel)`
- **ctor** `registerMetaObject(data -> null)`
- **ctor** `registerMetaObject(data -> null)`
- **ctor** `registerMetaObject(data -> null)`
- **ctor** `registerMetaObject(data -> null)`
- **ctor** `registerMetaObject(data -> null)`
- **ctor** `registerMetaObject(data -> null)`
- **ctor** `registerMetaObject(data -> null)`
- **ctor** `sendPlayInteract(entity, context, chain, false)`
- **ctor** `sendPlayInteract(entity, context, chain, true)`
- **ctor** `sendPlayInteract(entity, context, chain, false)`
- **method** `void sendPlayInteract(@Nonnull Ref<EntityStore> entity, @Nonnull InteractionContext context, @Nonnull InteractionChain chain, boolean cancel)`  
  _private_
- **method** `void simulateTick(@Nonnull Ref<EntityStore> ref, @Nonnull LivingEntity entity, boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _final_
- **ctor** `simulateTick0(firstRun, time, type, context, cooldownHandler)`
- **method** `void simulateTick0(boolean paramBoolean, float paramFloat, @Nonnull InteractionType paramInteractionType, @Nonnull InteractionContext paramInteractionContext, @Nonnull CooldownHandler paramCooldownHandler)`  
  _abstract_
- **ctor** `switch(data.state)`
- **ctor** `switch(data.state)`
- **ctor** `switch(state)`
- **method** `void tick(@Nonnull Ref<EntityStore> ref, @Nonnull LivingEntity entity, boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _final_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **method** `void tick0(boolean paramBoolean, float paramFloat, @Nonnull InteractionType paramInteractionType, @Nonnull InteractionContext paramInteractionContext, @Nonnull CooldownHandler paramCooldownHandler)`  
  _abstract_
- **method** `boolean tickInternal(@Nonnull LivingEntity entity, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context)`  
  _private_
- **ctor** `toIntArray()`
- **method** `Interaction toPacket()`  
  _final_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_
- **ctor** `trySkipChain(ref, time, context, data)`
- **ctor** `trySkipChain(ref, time, context, data)`
- **method** `void trySkipChain(@Nonnull Ref<EntityStore> ref, float time, @Nonnull InteractionContext context, @Nonnull InteractionSyncData data)`  
  _private_
- **method** `boolean walk(@Nonnull Collector paramCollector, @Nonnull InteractionContext paramInteractionContext)`  
  _abstract_

