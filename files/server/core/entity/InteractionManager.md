# server/core/entity/InteractionManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/InteractionManager.java`

## Types

### class `InteractionManager`

```java
public class InteractionManager implements Component<EntityStore> /* */
```

#### Fields

- `HytaleLogger.Api api`
- `int baseOpIndex`
- `int baseOpIndex`
- `Predicate<InteractionChain> cachedTickChain`  
  _final_
- `int callDepth`
- `InteractionChain chain`
- `InteractionChain chain`
- `return chain`
- `InteractionChain chain`
- `InteractionChain chain`
- `InteractionChain chain`
- `Int2ObjectMap<InteractionChain> chains`  
  _final_
- `ObjectList<InteractionChain> chainStartQueue`  
  _final_
- `boolean changed`
- `return changed`
- `boolean clearFlag`
- `CommandBuffer<EntityStore> commandBuffer`  
  _protected_
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `InteractionContext context`
- `InteractionContext context`
- `HytaleLogger.Api context`
- `InteractionContext context`
- `InteractionContext context`
- `HytaleLogger.Api context`
- `InteractionContext context`
- `InteractionCooldown cooldown`
- `float[] cooldownChargeTimes`
- `float cooldownDt`
- `CooldownHandler cooldownHandler`  
  _final_
- `String cooldownId`
- `float cooldownTime`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx`
- `HytaleLogger.Api ctx1`
- `int currentOp`
- `Operation currentOp`
- `RootInteraction currentRoot`
- `InteractionChainData data`
- `float[] DEFAULT_CHARGE_TIMES`  
  _final_
- `boolean desynced`
- `LivingEntity entity`  
  _final_
- `EntityStore entityComponentStore`
- `Inventory entityInventory`
- `Ref<EntityStore> entityReference`
- `InteractionEntry entry`
- `InteractionEntry entry`
- `InteractionEntry entry`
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
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `InteractionChain fc`
- `boolean finished`
- `boolean first`
- `boolean firstRun`
- `boolean firstRun`
- `InteractionChain fork`
- `SyncInteractionChain[] forks`
- `GameMode gameMode`
- `float[] globalTimeShift`  
  _final_
- `boolean[] globalTimeShiftDirty`  
  _final_
- `boolean hasRemoteClient`  
  _private_
- `int highestChainId`
- `Vector3f hit`
- `int i`
- `int i`
- `int i`
- `int i`
- `ForkedChainId id`
- `ForkedChainId id`
- `int index`
- `int index`
- `int index`
- `InteractionEntry interaction`
- `Interaction interaction`
- `Interaction interaction`
- `InteractionChain interactionChain`
- `InteractionChain interactionChain`
- `ObjectList<InteractionSyncData> interactionData`
- `IInteractionSimulationHandler interactionSimulationHandler`  
  _final_
- `boolean interruptRecharge`
- `Inventory inventory`
- `Iterator<SyncInteractionChain> it`
- `ItemStack itemInHand`
- `ItemStack itemStack`
- `continue label67`
- `continue label67`
- `int last`
- `int lastClientChainId`  
  _private_
- `ForkedChainId lastId`
- `int lastServerChainId`  
  _private_
- `HytaleLogger LOGGER`  
  _final_
- `InteractionManager manager`
- `return manager`
- `double MAX_REACH_DISTANCE`  
  _final_
- `int maxOperations`
- `int maxOperations`
- `List<InteractionChain> newForks`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList objectArrayList`
- `ObjectIterator<InteractionChain> objectIterator`
- `ObjectListIterator<InteractionChain> objectListIterator`
- `Operation operation`
- `Operation operation`
- `Operation operation`
- `Operation operation`
- `SyncInteractionChain packet`
- `SyncInteractionChain packet`
- `SyncInteractionChain packet`
- `return packet`
- `Deque<SyncInteractionChain> packetQueue`
- `long packetQueueTime`  
  _private_
- `InteractionChain parent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRef`  
  _final_
- `UUID proxyId`
- `Ref<EntityStore> proxyTarget`
- `long queuedTime`
- `Ref<EntityStore> ref`
- `InteractionSyncData returnData`
- `return returnData`
- `return returnData`
- `RootInteraction root`
- `RootInteraction root`
- `RootInteraction root`
- `RootInteraction root`
- `String rootId`
- `RootInteraction rootInteraction`
- `RootInteraction rootInteraction`
- `String rootInteractionId`
- `String rootInteractionId`
- `InteractionSyncData serverData`
- `int serverDataHashCode`
- `String serverItemInHandId`
- `String serverUtilityItemId`
- `RootInteractionSettings settings`
- `boolean shouldRemove`
- `return shouldRemove`
- `Operation simOp`
- `WaitForDataFrom simWaitFrom`
- `InteractionState state`  
  _final_
- `InteractionChain subChain`
- `InteractionChain subChain`
- `InteractionSyncData syncData`
- `ObjectList<SyncInteractionChain> syncPackets`  
  _final_
- `BlockPosition targetBlock`
- `InteractionChain.TempChain tempChain`
- `ObjectList<InteractionSyncData> tempSyncDataList`  
  _final_
- `long threshold`
- `long threshold`
- `long threshold`
- `long threshold`
- `long tickTime`
- `float tickTimeDilation`
- `float tickTimeDilation`
- `float tickTimeDilation`
- `float time`
- `float time`
- `TimeResource timeResource`
- `TimeResource timeResource`
- `TimeResource timeResource`
- `TimeResource timeResource`
- `TimeResource timeResource`
- `boolean timeShiftsDirty`  
  _private_
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `InteractionType type`
- `Int2ObjectMap<InteractionChain> unmodifiableChains`  
  _final_
- `ItemStack utilityItem`
- `return val`
- `return val`
- `long waitMillis`
- `long waitMillis`
- `long waitMillis`
- `long waitMillis`
- `boolean wasWrong`
- `World world`
- `World world`
- `World world1`

#### Methods / Constructors

- **ctor** `add(chain)`
- **ctor** `add(chain)`
- **ctor** `add(chain)`
- **ctor** `add(packet)`
- **ctor** `apply(chain, interaction, val)`
- **method** `boolean applyRules(@Nonnull InteractionContext context, @Nonnull InteractionChainData data, @Nonnull InteractionType type, @Nonnull RootInteraction rootInteraction)`  
  _public_
- **method** `boolean applyRules(@Nullable InteractionChainData data, @Nonnull InteractionType type, int heldItemSlot, @Nullable RootInteraction rootInteraction, @Nonnull Map<?, InteractionChain> chains, @Nullable List<InteractionChain> chainsToCancel)`  
  _static_
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.SEVERE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINEST)`
- **ctor** `cancelChains(interactionChain)`
- **method** `void cancelChains(@Nonnull InteractionChain chain)`  
  _public_
- **ctor** `cancelChains(fork)`
- **method** `boolean canRun(@Nonnull InteractionType type, @Nonnull RootInteraction rootInteraction)`  
  _public_
- **method** `boolean canRun(@Nonnull InteractionType type, short equipSlot, @Nonnull RootInteraction rootInteraction)`  
  _public_
- **ctor** `catch(ChainCancelledException e)`
- **method** `public ChainCancelledException(@Nonnull InteractionState state)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `clearAllGlobalTimeShift(dt)`
- **method** `void clearAllGlobalTimeShift(float dt)`  
  _public_
- **ctor** `clearInteractionSyncData(index)`
- **ctor** `clearInteractionSyncData(last)`
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `consumeDesyncFlag()`
- **method** `new CooldownHandler()`
- **method** `void copyFrom(@Nonnull InteractionManager interactionManager)`  
  _public_
- **ctor** `copyFrom(this)`
- **ctor** `deinitEntry(chain, entry, this.entity)`
- **ctor** `deinitEntry(chain, entry, this.entity)`
- **ctor** `deinitEntry(chain, entry, this.entity)`
- **ctor** `deinitEntry(chain, entry, this.entity)`
- **ctor** `doTickChain(ref, chain)`
- **method** `void doTickChain(@Nonnull Ref<EntityStore> ref, @Nonnull InteractionChain chain)`  
  _private_
- **ctor** `executeChain(ref, commandBuffer, chain)`
- **ctor** `executeChain(ref, commandBuffer, chain)`
- **method** `void executeChain(@Nonnull Ref<EntityStore> ref, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionChain chain)`  
  _public_
- **ctor** `executeChain0(ref, interactionChain)`
- **ctor** `executeChain0(ref, chain)`
- **method** `void executeChain0(@Nonnull Ref<EntityStore> ref, @Nonnull InteractionChain chain)`  
  _private_
- **ctor** `fill(this.globalTimeShiftDirty, false)`
- **ctor** `finished()`
- **ctor** `flagDesync()`
- **ctor** `flagDesync()`
- **ctor** `flagDesync()`
- **ctor** `for(ObjectListIterator<InteractionChain> objectListIterator = this.chainStartQueue.iterator()`
- **ctor** `for(float shift : this.globalTimeShift)`
- **ctor** `for(SyncInteractionChain fork : packet.newForks)`
- **ctor** `for(int i = 0; i < packet.interactionData.length; i++)`
- **ctor** `for(InteractionChain interactionChain : objectArrayList)`
- **ctor** `for(int i = 0; i < newForks.size()`
- **ctor** `for(int i = 0; i < this.globalTimeShift.length; i++)`
- **ctor** `for(String id : interactionIds)`
- **method** `T forEachInteraction(@Nonnull TriFunction<InteractionChain, Interaction, T, T> func, @Nonnull T val)`
- **method** `T forEachInteraction(@Nonnull Map<?, InteractionChain> chains, @Nonnull TriFunction<InteractionChain, Interaction, T, T> func, @Nonnull T val)`
- **ctor** `forEnclosingClass()`
- **ctor** `forProxyEntity(this, this.entity, proxyTarget)`
- **ctor** `get(packet.chainId)`
- **ctor** `get(chainId)`
- **ctor** `get(gameMode)`
- **ctor** `get(type)`
- **ctor** `get(i)`
- **ctor** `getActiveHotbarItem()`
- **ctor** `getAsset(rootId)`
- **ctor** `getAsset(rootInteractionId)`
- **ctor** `getAsset(id)`
- **ctor** `getBaseBlock(packet.data.blockPosition)`
- **ctor** `getCallDepth()`
- **ctor** `getCallDepth()`
- **ctor** `getCallDepth()`
- **method** `InteractionChain getChain(int chainId, @Nullable ForkedChainId forkedChainId)`  
  _private_
- **method** `Int2ObjectMap<InteractionChain> getChains()`  
  _public_
- **ctor** `getContext()`
- **ctor** `getContext()`
- **ctor** `getContext()`
- **ctor** `getCooldown()`
- **ctor** `getDefaultCooldown(type)`
- **ctor** `getEntityStore()`
- **ctor** `getForkedChain(id)`
- **ctor** `getForkedChain(id)`
- **method** `float getGlobalTimeShift(@Nonnull InteractionType type)`  
  _public_
- **ctor** `getId()`
- **ctor** `getInnerOperation()`
- **ctor** `getInteraction(index)`
- **ctor** `getInteractionPacketQueue()`
- **method** `IInteractionSimulationHandler getInteractionSimulationHandler()`  
  _public_
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getItemInHand()`
- **ctor** `getItemStack(equipSlot)`
- **ctor** `getNewForks()`
- **ctor** `getOperationCounter()`
- **ctor** `getOperationCounter()`
- **ctor** `getOperationCounter()`
- **ctor** `getOperationIndex()`
- **ctor** `getOperationIndex()`
- **ctor** `getOperationMax()`
- **ctor** `getOperationMax()`
- **ctor** `getOperationMax()`
- **ctor** `getOperationMax()`
- **method** `long getOperationTimeoutThreshold()`  
  _private_
- **ctor** `getOperationTimeoutThreshold()`
- **ctor** `getOperationTimeoutThreshold()`
- **ctor** `getOperationTimeoutThreshold()`
- **ctor** `getOperationTimeoutThreshold()`
- **ctor** `getOperationTimeoutThreshold()`
- **ctor** `getOrCreateTempForkedChain(id)`
- **ctor** `getReference()`
- **ctor** `getRefFromNetworkId(packet.data.entityId)`
- **ctor** `getRefFromUUID(proxyId)`
- **ctor** `getRootInteraction()`
- **ctor** `getRootInteraction()`
- **ctor** `getRootInteraction()`
- **ctor** `getRootInteraction()`
- **ctor** `getRootInteraction()`
- **ctor** `getRootInteraction()`
- **ctor** `getRootInteraction()`
- **ctor** `getRootInteractionId(type)`
- **ctor** `getRootInteractionId(type)`
- **ctor** `getRootInteractionOrUnknown(rootInteractionId)`
- **ctor** `getServerDataHashCode()`
- **ctor** `getServerState()`
- **ctor** `getServerState()`
- **ctor** `getServerState()`
- **method** `ObjectList<SyncInteractionChain> getSyncPackets()`  
  _public_
- **ctor** `getTempForkedChain(id)`
- **ctor** `getTimeDilationModifier()`
- **ctor** `getTimeDilationModifier()`
- **ctor** `getTimeDilationModifier()`
- **ctor** `getTimeInSeconds(tickTime)`
- **ctor** `getTimeInSeconds(tickTime)`
- **ctor** `getTimeShift()`
- **ctor** `getTimeShift()`
- **ctor** `getUtilityItem()`
- **ctor** `getUtilityItem()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `handleCancelledChain(ref, chain)`
- **ctor** `handleCancelledChain(ref, chain)`
- **method** `void handleCancelledChain(@Nonnull Ref<EntityStore> ref, @Nonnull InteractionChain chain)`  
  _private_
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(this.playerRef != null)`
- **ctor** `if(playerComponent != null)`
- **ctor** `if(this.playerRef != null)`
- **ctor** `if(cooldownDt > 0.0F)`
- **ctor** `if(packet.desync)`
- **ctor** `if(chain != null && packet.forkedId != null)`
- **ctor** `if(subChain == null)`
- **ctor** `if(chain == null && !finished)`
- **ctor** `if(this.packetQueueTime == 0L)`
- **ctor** `if(chain != null)`
- **ctor** `if(desynced)`
- **ctor** `if(shouldRemove)`
- **ctor** `if(chain != null && forkedChainId != null)`
- **ctor** `if(subChain == null)`
- **ctor** `if(operation == null)`
- **ctor** `if(!this.hasRemoteClient && simWaitFrom != WaitForDataFrom.Server)`
- **ctor** `if(!this.hasRemoteClient && simWaitFrom == WaitForDataFrom.Server)`
- **ctor** `if(!this.hasRemoteClient)`
- **ctor** `if(currentOp >= maxOperations)`
- **ctor** `if(currentOp < maxOperations || callDepth == 0)`
- **ctor** `if(callDepth == 0 && currentOp >= maxOperations)`
- **ctor** `if(i != 0)`
- **ctor** `if(waitMillis > threshold)`
- **ctor** `if(operation == null)`
- **ctor** `if(!packet.initial)`
- **ctor** `if(packet.forkedId == null)`
- **ctor** `if(packet.forkedId != null)`
- **ctor** `if(index <= 0)`
- **ctor** `if(index <= this.lastClientChainId)`
- **ctor** `if(proxyTarget == null)`
- **ctor** `if(rootInteractionId == null)`
- **ctor** `if(this.playerRef != null)`
- **ctor** `if(this.playerRef != null)`
- **ctor** `if(packet.data.blockPosition != null)`
- **ctor** `if(packet.data.entityId >= 0)`
- **ctor** `if(entityReference != null)`
- **ctor** `if(packet.data.targetSlot != Integer.MIN_VALUE)`
- **ctor** `if(packet.data.hitLocation != null)`
- **ctor** `if(packet.data.hitDetail != null)`
- **ctor** `if(packet.newForks != null)`
- **ctor** `if(packet.interactionData == null)`
- **ctor** `if(syncData != null)`
- **ctor** `if(interaction != null && chainSyncStorage instanceof InteractionChain)`
- **ctor** `if(cooldown != null)`
- **ctor** `if(cooldown.chargeTimes != null && cooldown.chargeTimes.length > 0)`
- **ctor** `if(cooldown.clickBypass && remote)`
- **ctor** `if(settings != null && settings.allowSkipChainOnClick && remote)`
- **ctor** `if(this.playerRef != null)`
- **ctor** `if(this.playerRef != null)`
- **ctor** `if(this.timeShiftsDirty)`
- **ctor** `if(!this.globalTimeShiftDirty[i])`
- **ctor** `if(operation != null)`
- **ctor** `if(operation instanceof Interaction)`
- **ctor** `if(rootInteraction == null)`
- **ctor** `if(rootInteractionId == null)`
- **ctor** `if(rootInteraction == null)`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException("Can't shift backwards")`
- **method** `new IllegalArgumentException("Failed to find interaction: " + id)`
- **ctor** `initChain(type, context, rootInteraction, false)`
- **ctor** `initChain(type, context, rootInteraction, false)`
- **method** `InteractionChain initChain(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull RootInteraction rootInteraction, boolean forceRemoteSync)`  
  _public_
- **method** `InteractionChain initChain(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull RootInteraction rootInteraction, int entityId, @Nullable BlockPosition blockPosition, boolean forceRemoteSync)`  
  _public_
- **method** `InteractionChain initChain(@Nonnull InteractionChainData data, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull RootInteraction rootInteraction, @Nullable Runnable onCompletion, boolean forceRemoteSync)`  
  _public_
- **ctor** `initEntry(chain, entry, this.entity)`
- **ctor** `initEntry(chain, entry, this.entity)`
- **ctor** `initEntry(chain, entry, this.entity)`
- **ctor** `initEntry(chain, entry, this.entity)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new InteractionChainData(entityId, UUIDUtil.EMPTY_UUID, null, null, blockPosition, -2147483648, null)`
- **method** `public InteractionManager(@Nonnull LivingEntity entity, @Nullable PlayerRef playerRef, @Nonnull IInteractionSimulationHandler simulationHandler)`
- **method** `new InteractionManager(this.entity, this.playerRef, this.interactionSimulationHandler)`
- **ctor** `into(context, null)`
- **ctor** `into(context, interaction)`
- **ctor** `isEmpty()`
- **ctor** `isEmpty()`
- **ctor** `isEmpty()`
- **method** `boolean isOnCooldown(@Nonnull Ref<EntityStore> ref, @Nonnull InteractionType type, @Nonnull RootInteraction root, boolean remote)`  
  _private_
- **ctor** `isOnCooldown(root, cooldownId, cooldownTime, cooldownChargeTimes, interruptRecharge)`
- **ctor** `isWaitingForClientReady()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `log("Client packet flagged as desync")`
- **ctor** `log("Discarding packet due to queuing for too long: %s", packet)`
- **ctor** `log("Discarding packet due to desync: %s", packet)`
- **ctor** `log("Discarding: %s", v)`
- **ctor** `log("Got syncStart for %d-%s but packet wasn't the first.", index, packet.forkedId)`
- **ctor** `log("Can't start a forked chain from the client: %d %s", index, packet.forkedId)`
- **ctor** `log("Invalid client chainId! Got %d but client id's should be > 0", index)`
- **ctor** `log("Invalid client chainId! The last clientChainId was %d but just got %d", this.lastClientChainId, index)`
- **ctor** `log("Proxy entity never spawned")`
- **ctor** `log("Add Chain: %d, %s", index, chain)`
- **ctor** `makeSyncPacket(chain, operationBaseIndex, interactionData)`
- **method** `SyncInteractionChain makeSyncPacket(@Nonnull InteractionChain chain, int operationBaseIndex, @Nullable List<InteractionSyncData> interactionData)`  
  _static_
- **ctor** `makeSyncPacket(fc, 0, null)`
- **ctor** `max(cooldownDt, shift)`
- **ctor** `max(highestChainId, packet.chainId)`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `nextOperationIndex()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `onCompletion(this.cooldownHandler, this.hasRemoteClient)`
- **ctor** `onCompletion(this.cooldownHandler, this.hasRemoteClient)`
- **ctor** `outof()`
- **ctor** `outof()`
- **ctor** `popRoot()`
- **ctor** `put(index, chain)`
- **ctor** `put(index, chain)`
- **ctor** `putInteractionSyncData(index, syncData)`
- **ctor** `putMetaObject(Interaction.TARGET_BLOCK, targetBlock)`
- **ctor** `putMetaObject(Interaction.TARGET_BLOCK_RAW, packet.data.blockPosition)`
- **ctor** `putMetaObject(Interaction.TARGET_ENTITY, entityReference)`
- **ctor** `putMetaObject(Interaction.HIT_DETAIL, packet.data.hitDetail)`
- **method** `void queueExecuteChain(@Nonnull InteractionChain chain)`  
  _public_
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `removeIf(this.cachedTickChain)`
- **ctor** `removeIf(this.cachedTickChain)`
- **ctor** `removeIf(this.cachedTickChain)`
- **ctor** `removeInteractionIfFinished(ref, chain, entry)`
- **method** `void removeInteractionIfFinished(@Nonnull Ref<EntityStore> ref, @Nonnull InteractionChain chain, @Nonnull InteractionEntry entry)`  
  _private_
- **ctor** `removeInteractionIfFinished(ref, chain, entry)`
- **ctor** `removeInteractionIfFinished(ref, interactionChain, interaction)`
- **ctor** `resetCooldown(cooldownId, cooldownTime, cooldownChargeTimes, interruptRecharge)`
- **ctor** `resetCooldown(cooldownId, cooldownTime, cooldownChargeTimes, interruptRecharge)`
- **method** `new RuntimeException("Simulation failed")`
- **ctor** `sendCancelPacket(packet.chainId, packet.forkedId)`
- **ctor** `sendCancelPacket(packet.chainId, packet.forkedId)`
- **ctor** `sendCancelPacket(v.chainId, v.forkedId)`
- **ctor** `sendCancelPacket(chain)`
- **ctor** `sendCancelPacket(chain)`
- **ctor** `sendCancelPacket(index, packet.forkedId)`
- **ctor** `sendCancelPacket(index, packet.forkedId)`
- **ctor** `sendCancelPacket(index, packet.forkedId)`
- **ctor** `sendCancelPacket(index, packet.forkedId)`
- **ctor** `sendCancelPacket(index, packet.forkedId)`
- **ctor** `sendCancelPacket(index, packet.forkedId)`
- **ctor** `sendCancelPacket(index, packet.forkedId)`
- **ctor** `sendCancelPacket(index, packet.forkedId)`
- **ctor** `sendCancelPacket(chain)`
- **method** `void sendCancelPacket(@Nonnull InteractionChain chain)`  
  _private_
- **method** `void sendCancelPacket(int chainId, @Nonnull ForkedChainId forkedChainId)`  
  _public_
- **ctor** `sendCancelPacket(chain)`
- **method** `void sendSyncPacket(@Nonnull InteractionChain chain, int operationBaseIndex, @Nullable List<InteractionSyncData> interactionData)`  
  _public_
- **method** `InteractionSyncData serverTick(@Nonnull Ref<EntityStore> ref, @Nonnull InteractionChain chain, long tickTime)`  
  _private_
- **ctor** `setBaseForkedChainId(id)`
- **ctor** `setBaseForkedChainId(id)`
- **ctor** `setBaseForkedChainId(lastId)`
- **ctor** `setChainData(packet.data)`
- **ctor** `setChainId(index)`
- **ctor** `setChainId(index)`
- **ctor** `setClientState(e.state)`
- **ctor** `setClientState(packet.state)`
- **ctor** `setClientState(packet.state)`
- **ctor** `setClientState(InteractionState.Failed)`
- **ctor** `setClientState(InteractionState.Failed)`
- **ctor** `setClientState(InteractionState.Failed)`
- **ctor** `setForkedChainId(packet.forkedId)`
- **method** `void setGlobalTimeShift(@Nonnull InteractionType type, float shift)`  
  _public_
- **method** `void setHasRemoteClient(boolean hasRemoteClient)`  
  _public_
- **ctor** `setOperationCounter(maxOperations)`
- **ctor** `setPreTicked(false)`
- **ctor** `setPreTicked(true)`
- **ctor** `setPreTicked(true)`
- **ctor** `setSentInitial(true)`
- **ctor** `setServerState(e.state)`
- **ctor** `setServerState(InteractionState.Failed)`
- **ctor** `setServerState(InteractionState.Failed)`
- **ctor** `setServerState(InteractionState.Failed)`
- **ctor** `setTimeShift(0.0F)`
- **ctor** `setTimestamp(tickTime, time)`
- **ctor** `setTimestamp(tickTime, time)`
- **ctor** `setUseSimulationState(true)`
- **ctor** `setUseSimulationState(false)`
- **ctor** `simulationTick(ref, chain, tickTime)`
- **ctor** `simulationTick(ref, chain, tickTime)`
- **method** `void simulationTick(@Nonnull Ref<EntityStore> ref, @Nonnull InteractionChain chain, long tickTime)`  
  _private_
- **ctor** `start()`
- **method** `void startChain(@Nonnull Ref<EntityStore> ref, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull RootInteraction rootInteraction)`  
  _public_
- **ctor** `startChain(ref, commandBuffer, type, context, root)`
- **ctor** `switch(type)`
- **ctor** `sync(ref, tempChain, packet)`
- **ctor** `sync(ref, chain, packet)`
- **ctor** `sync(ref, chain, packet)`
- **method** `void sync(@Nonnull Ref<EntityStore> ref, @Nonnull ChainSyncStorage chainSyncStorage, @Nonnull SyncInteractionChain packet)`  
  _public_
- **ctor** `syncFork(ref, this, fork)`
- **method** `boolean syncStart(@Nonnull Ref<EntityStore> ref, @Nonnull SyncInteractionChain packet)`  
  _private_
- **method** `void tick(@Nonnull Ref<EntityStore> ref, @Nonnull CommandBuffer<EntityStore> commandBuffer, float dt)`  
  _public_
- **ctor** `tick(dt)`
- **ctor** `tick(cooldownDt)`
- **method** `boolean tickChain(@Nonnull InteractionChain chain)`  
  _private_
- **method** `boolean tryConsumePacketQueue(@Nonnull Ref<EntityStore> ref, @Nonnull Deque<SyncInteractionChain> packetQueue)`  
  _private_
- **method** `void tryRunHeldInteraction(@Nonnull Ref<EntityStore> ref, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type)`  
  _public_
- **method** `void tryRunHeldInteraction(@Nonnull Ref<EntityStore> ref, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, short equipSlot)`  
  _public_
- **method** `boolean tryStartChain(@Nonnull Ref<EntityStore> ref, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull RootInteraction rootInteraction)`  
  _public_
- **ctor** `unmodifiable(this.chains)`
- **ctor** `updateServerState()`
- **ctor** `updateServerState()`
- **ctor** `updateSimulatedState()`
- **ctor** `updateSimulatedState()`
- **ctor** `updateSimulatedState()`
- **ctor** `updateSyncPosition(index)`
- **method** `boolean waitingForClient(@Nonnull Ref<EntityStore> ref)`  
  _private_
- **ctor** `walk(collector, context)`
- **method** `void walkChain(@Nonnull Ref<EntityStore> ref, @Nonnull Collector collector, @Nonnull InteractionType type, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `walkChain(ref, collector, type, null, componentAccessor)`
- **method** `void walkChain(@Nonnull Ref<EntityStore> ref, @Nonnull Collector collector, @Nonnull InteractionType type, @Nullable RootInteraction rootInteraction, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void walkChain(@Nonnull Collector collector, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable RootInteraction rootInteraction)`  
  _static_
- **method** `boolean walkInteraction(@Nonnull Collector collector, @Nonnull InteractionContext context, @Nonnull CollectorTag tag, @Nullable String id)`  
  _static_
- **method** `boolean walkInteractions(@Nonnull Collector collector, @Nonnull InteractionContext context, @Nonnull CollectorTag tag, @Nonnull String[] interactionIds)`  
  _static_
- **ctor** `while(id != null)`
- **ctor** `while(id != null)`
- **ctor** `while(id != null)`
- **ctor** `while(true)`
- **ctor** `while(callDepth > 0)`

### class `ChainCancelledException`

```java
static class ChainCancelledException extends RuntimeException /* */
```

#### Fields

- `InteractionState state`  
  _final_

#### Methods / Constructors

- **method** `public ChainCancelledException(@Nonnull InteractionState state)`

