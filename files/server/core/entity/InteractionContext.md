# server/core/entity/InteractionContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/InteractionContext.java`

## Types

### class `InteractionContext`

```java
public class InteractionContext
```

#### Fields

- `InteractionChain chain`  
  _private_
- `CommandBuffer<EntityStore> commandBuffer`
- `CommandBuffer<EntityStore> commandBuffer`
- `InteractionContext ctx`
- `return ctx`
- `InteractionChainData data`
- `String>> DEFAULT_VAR_GETTER`
- `LivingEntity entity`  
  _private_
- `LivingEntity entity`
- `Inventory entityInventory`
- `Inventory entityInventory`
- `InteractionEntry entry`  
  _private_
- `InteractionChain forkChain`
- `return forkChain`
- `ForkedChainId forkedChainId`
- `GameMode gameMode`
- `ItemStack heldItem`  
  _private_
- `Item heldItem`
- `ItemContainer heldItemContainer`  
  _final_
- `int heldItemSectionId`  
  _final_
- `byte heldItemSlot`  
  _final_
- `String hitDetail`
- `Vector4d hitLocation`
- `int index`
- `String interactionId`
- `return interactionId`
- `String interactionIds`
- `return interactionIds`
- `InteractionManager interactionManager`  
  _final_
- `Interactions interactions`
- `String>> interactionVarsGetter`
- `Item item`
- `Label[] labels`  
  _private_
- `HytaleLogger LOGGER`  
  _final_
- `DynamicMetaStore<InteractionContext> metaStore`  
  _final_
- `NetworkId networkComponent`
- `int networkId`
- `NetworkId networkIdComponent`
- `ForkedChainId newChainId`
- `return null`
- `return null`
- `Item originalItemType`  
  _final_
- `Ref<EntityStore> owningEntity`  
  _final_
- `Player playerComponent`
- `int prioPrimary`
- `int prioSecondary`
- `ForkedChainId root`
- `Ref<EntityStore> runningForEntity`  
  _final_
- `int selectedInventory`
- `RootInteractionSettings settings`
- `Integer slot`
- `EntitySnapshot snapshot`
- `return snapshot`
- `SnapshotBuffer snapshotBufferComponent`
- `SnapshotProvider snapshotProvider`  
  _private_
- `BlockPosition targetBlock`
- `Ref<EntityStore> targetEntity`
- `InteractionChain.TempChain tempData`
- `TransformComponent transformComponent`
- `UnarmedInteractions unarmedInteraction`

#### Methods / Constructors

- **ctor** `allowSkipChainOnClick()`
- **method** `boolean allowSkipChainOnClick()`  
  _public_
- **ctor** `apply(this)`
- **ctor** `copyFrom(this.metaStore)`
- **ctor** `copyTempFrom(tempData)`
- **method** `ItemContext createHeldItemContext()`  
  _public_
- **method** `String> defaultGetVars(@Nonnull InteractionContext c)`
- **method** `void deinitEntry(InteractionChain chain, InteractionEntry entry, LivingEntity entity)`
- **method** `InteractionContext duplicate()`  
  _public_
- **method** `void execute(@Nonnull RootInteraction nextInteraction)`  
  _public_
- **ctor** `forEnclosingClass()`
- **method** `InteractionContext forInteraction(@Nonnull InteractionManager manager, @Nonnull Ref<EntityStore> ref, @Nonnull InteractionType type, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `return forInteraction(manager, ref, type, 0, componentAccessor)`
- **method** `InteractionContext forInteraction(@Nonnull InteractionManager manager, @Nonnull Ref<EntityStore> ref, @Nonnull InteractionType type, int equipSlot, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `InteractionChain fork(@Nonnull InteractionContext context, @Nonnull RootInteraction rootInteraction, boolean predicted)`  
  _public_
- **method** `InteractionChain fork(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull RootInteraction rootInteraction, boolean predicted)`  
  _public_
- **method** `return fork(data, type, context, rootInteraction, predicted)`
- **method** `InteractionChain fork(@Nonnull InteractionChainData data, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull RootInteraction rootInteraction, boolean predicted)`  
  _public_
- **method** `new ForkedChainId(forkedChainId)`
- **method** `InteractionContext forProxyEntity(InteractionManager manager, @Nonnull LivingEntity entity, Ref<EntityStore> runningForEntity)`  
  _static_
- **ctor** `get(type)`
- **ctor** `get(gameMode)`
- **ctor** `getAsset("Empty")`
- **method** `InteractionChain getChain()`  
  _public_
- **ctor** `getChainId()`
- **method** `InteractionSyncData getClientState()`  
  _public_
- **ctor** `getClientState()`
- **ctor** `getCommandBuffer()`
- **method** `CommandBuffer<EntityStore> getCommandBuffer()`  
  _public_
- **ctor** `getCommandBuffer()`
- **method** `Ref<EntityStore> getEntity()`  
  _public_
- **ctor** `getEntity(ref, componentAccessor)`
- **method** `InteractionEntry getEntry()`  
  _public_
- **ctor** `getForkedChainId()`
- **method** `ItemStack getHeldItem()`  
  _public_
- **method** `ItemContainer getHeldItemContainer()`  
  _public_
- **method** `int getHeldItemSectionId()`  
  _public_
- **method** `byte getHeldItemSlot()`  
  _public_
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getIfPresentMetaObject(Interaction.TARGET_ENTITY)`
- **ctor** `getIfPresentMetaObject(Interaction.HIT_LOCATION)`
- **ctor** `getIfPresentMetaObject(Interaction.HIT_DETAIL)`
- **ctor** `getIfPresentMetaObject(Interaction.TARGET_BLOCK_RAW)`
- **ctor** `getIfPresentMetaObject(Interaction.TARGET_ENTITY)`
- **ctor** `getIfPresentMetaObject(Interaction.TARGET_BLOCK)`
- **method** `DynamicMetaStore<Interaction> getInstanceStore()`  
  _public_
- **ctor** `getInteractionId(type)`
- **method** `InteractionManager getInteractionManager()`  
  _public_
- **method** `String> getInteractionVars()`
- **ctor** `getInteractionVars()`
- **method** `String>> getInteractionVarsGetter()`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getItemInHand()`
- **method** `Label getLabel(int index)`  
  _public_
- **ctor** `getMetaObject(Interaction.TARGET_SLOT)`
- **ctor** `getMetaObject(Interaction.TARGET_SLOT)`
- **method** `DynamicMetaStore<InteractionContext> getMetaStore()`  
  _public_
- **ctor** `getMetaStore()`
- **method** `int getOperationCounter()`  
  _public_
- **ctor** `getOperationCounter()`
- **method** `Item getOriginalItemType()`  
  _public_
- **method** `Ref<EntityStore> getOwningEntity()`  
  _public_
- **ctor** `getPriorityFor(type, PrioritySlot.MainHand)`
- **ctor** `getPriorityFor(type, PrioritySlot.OffHand)`
- **method** `String getRootInteractionId(@Nonnull InteractionType type)`  
  _public_
- **method** `InteractionSyncData getServerState()`  
  _public_
- **ctor** `getServerState()`
- **method** `EntitySnapshot getSnapshot(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `EntitySnapshot getSnapshot(CommandBuffer<EntityStore> param1CommandBuffer, Ref<EntityStore> param1Ref, int param1Int)`
- **method** `InteractionSyncData getState()`  
  _public_
- **ctor** `getState()`
- **method** `BlockPosition getTargetBlock()`  
  _public_
- **method** `Ref<EntityStore> getTargetEntity()`  
  _public_
- **ctor** `getUtilityItem()`
- **method** `boolean hasLabels()`  
  _public_
- **ctor** `if(slot == null)`
- **ctor** `if(hitLocation != null)`
- **ctor** `if(hitDetail != null)`
- **ctor** `if(targetBlock != null)`
- **ctor** `if(forkedChainId != null)`
- **ctor** `if(tempData != null)`
- **ctor** `if(this.heldItemContainer == null || this.heldItem == null)`
- **ctor** `if(this.snapshotProvider != null)`
- **ctor** `if(snapshot != null)`
- **ctor** `if(interactions != null)`
- **ctor** `if(heldItem == null)`
- **ctor** `if(entity != null)`
- **ctor** `if(type == InteractionType.Equipped)`
- **ctor** `if(primary == null && secondary != null)`
- **method** `else if(primary != null && secondary != null)`
- **ctor** `if(prioPrimary == prioSecondary)`
- **method** `else if(prioPrimary < prioSecondary)`
- **ctor** `if(selectedInventory == -5)`
- **ctor** `if(item != null)`
- **method** `new IllegalArgumentException("Cannot use current context")`
- **method** `new IllegalArgumentException("Equipped interaction type requires a slot set")`
- **method** `void initEntry(@Nonnull InteractionChain chain, InteractionEntry entry, @Nullable LivingEntity entity)`
- **method** `new InteractionChain(forkedChainId, newChainId, type, context, data, rootInteraction, null, true)`
- **method** `private InteractionContext(@Nullable InteractionManager interactionManager, @Nullable Ref<EntityStore> owningEntity, int heldItemSectionId, @Nullable ItemContainer heldItemContainer, byte heldItemSlot, @Nullable ItemStack heldItem)`
- **method** `private InteractionContext(@Nullable InteractionManager interactionManager, @Nullable Ref<EntityStore> owningEntity, @Nullable Ref<EntityStore> runningForEntity, int heldItemSectionId, @Nullable ItemContainer heldItemContainer, byte heldItemSlot, @Nullable ItemStack heldItem)`
- **method** `new InteractionContext(this.interactionManager, this.owningEntity, this.runningForEntity, this.heldItemSectionId, this.heldItemContainer, this.heldItemSlot, this.heldItem)`
- **ctor** `intValue()`
- **method** `void jump(@Nonnull Label label)`  
  _public_
- **ctor** `log("Loading temp chain data for fork %s", newChainId)`
- **ctor** `putForkedChain(newChainId, forkChain)`
- **ctor** `putMetaObject(Interaction.TARGET_SLOT, slot)`
- **ctor** `removeTempForkedChain(newChainId, forkChain)`
- **ctor** `return(this.labels != null)`
- **ctor** `setChainId(index)`
- **method** `void setHeldItem(@Nullable ItemStack heldItem)`  
  _public_
- **method** `void setInteractionVarsGetter(Function<InteractionContext, Map<String, String>> interactionVarsGetter)`  
  _public_
- **method** `void setLabels(Label[] labels)`  
  _public_
- **method** `void setOperationCounter(int operationCounter)`  
  _public_
- **ctor** `setOperationCounter(operationCounter)`
- **ctor** `setPredicted(predicted)`
- **ctor** `setSimulatedOperationCounter(operationCounter)`
- **method** `void setSnapshotProvider(@Nullable SnapshotProvider snapshotProvider)`  
  _public_
- **method** `void setTimeShift(float shift)`  
  _public_
- **ctor** `setTimeShift(shift)`
- **ctor** `switch(type)`
- **ctor** `this(interactionManager, owningEntity, owningEntity, heldItemSectionId, heldItemContainer, heldItemSlot, heldItem)`
- **method** `String toString()`  
  _public_
- **ctor** `while(root.forkedId != null)`
- **method** `InteractionContext withoutEntity()`  
  _static_

### interface `SnapshotProvider`

```java
static interface SnapshotProvider
```

#### Methods / Constructors

- **method** `EntitySnapshot getSnapshot(CommandBuffer<EntityStore> param1CommandBuffer, Ref<EntityStore> param1Ref, int param1Int)`

