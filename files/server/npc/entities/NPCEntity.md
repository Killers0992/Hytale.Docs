# server/npc/entities/NPCEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/entities/NPCEntity.java`

## Types

### class `NPCEntity`

```java
public class NPCEntity extends LivingEntity /* */ implements INonPlayerCharacter /* */ implements INonPlayerCharacter /* */
```

#### Fields

- `ActiveAnimationComponent activeAnimationComponent`
- `String[] activeAnimations`
- `AlarmStore alarmStore`  
  _private_
- `ApplicationEffects applicationEffects`
- `IntSet> blackboardBlockChangeSets`
- `BlockEventView blackboardBlockChangeView`  
  _private_
- `IntList blackboardBlockTypeSets`  
  _private_
- `BlockTypeView blackboardBlockTypeView`  
  _private_
- `IntSet> blackboardEntityEventSets`
- `EntityEventView blackboardEntityEventView`  
  _private_
- `int[] cachedEffectIndexes`
- `float cachedEntityHorizontalSpeedMultiplier`  
  _private_
- `BuilderCodec<NPCEntity> CODEC`  
  _final_
- `DamageData damageData`  
  _final_
- `float despawnAnimationRemainingSeconds`  
  _private_
- `float despawnCheckRemainingSeconds`  
  _private_
- `float despawnRemainingSeconds`  
  _private_
- `EntityEffect effect`
- `EffectControllerComponent effectControllerComponent`
- `Environment environment`
- `int environmentIndex`  
  _private_
- `return false`
- `return false`
- `boolean hasLeashPosition`  
  _private_
- `double hoverHeight`  
  _private_
- `float hoverPhase`  
  _private_
- `float initialModelScale`  
  _private_
- `Ref<EntityStore> initiator`
- `Ref<EntityStore> initiator`
- `boolean isDespawning`  
  _private_
- `boolean isPlayer`
- `boolean isPlayer`
- `boolean isPlayingDespawnAnim`  
  _private_
- `boolean isSpawnTracked`  
  _private_
- `float leashHeading`  
  _private_
- `float leashPitch`  
  _private_
- `Vector3d leashPoint`  
  _final_
- `Model model`
- `Model model`
- `Model model`
- `ModelAsset modelAsset`
- `ModelComponent modelComponent`
- `ModelComponent modelComponent`
- `float multiplier`
- `String name`
- `NPCEntity npcComponent`
- `Vector3d oldPosition`  
  _final_
- `boolean oldState`
- `return oldState`
- `PathManager pathManager`  
  _private_
- `Set<UUID> reservedBy`  
  _final_
- `Role role`  
  _private_
- `int roleIndex`  
  _private_
- `String roleName`  
  _private_
- `int spawnConfigurationIndex`  
  _private_
- `String spawnConfigurationName`  
  _private_
- `Instant spawnInstant`  
  _private_
- `int spawnRoleIndex`  
  _private_
- `String spawnRoleName`  
  _private_
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `EventNotification> support`
- `EntityEventSupport support`
- `return true`
- `return true`
- `BlockTypeView view`
- `return view`
- `int worldgenId`  
  _private_

#### Methods / Constructors

- **ctor** `add(playerUUID)`
- **method** `void addBlackboardBlockChangeSets(@Nonnull BlockEventType type, @Nonnull IntSet sets)`  
  _public_
- **method** `void addBlackboardBlockTypeSets(IntList blackboardBlockSets)`  
  _public_
- **method** `void addBlackboardEntityEventSets(@Nonnull EntityEventType type, @Nonnull IntSet sets)`  
  _public_
- **method** `void addReservation(@Nonnull UUID playerUUID)`  
  _public_
- **method** `new AlarmStore()`
- **ctor** `assign(v)`
- **ctor** `assign(position)`
- **ctor** `assign(position)`
- **ctor** `assign(leashPoint)`
- **ctor** `build()`
- **method** `boolean canBreathe(@Nonnull Ref<EntityStore> ref, @Nonnull BlockMaterial breathingMaterial, int fluidId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `canBreathe(breathingMaterial, fluidId)`
- **method** `void clearDamageData()`  
  _public_
- **ctor** `contains(playerUUID)`
- **method** `Inventory createDefaultInventory()`  
  _protected_
- **ctor** `createScaledModel(modelAsset, this.initialModelScale)`
- **method** `new DamageData()`
- **ctor** `for(int cachedEffectIndex : cachedEffectIndexes)`
- **ctor** `getActiveAnimations()`
- **ctor** `getActiveEffectIndexes()`
- **method** `AlarmStore getAlarmStore()`  
  _public_
- **ctor** `getApplicationEffects()`
- **ctor** `getAsset(name)`
- **ctor** `getAsset(cachedEffectIndex)`
- **ctor** `getAssetOrDefault(npcEntity.environmentIndex, null)`
- **method** `IntSet getBlackboardBlockChangeSet(BlockEventType type)`  
  _public_
- **method** `IntSet> getBlackboardBlockChangeSets()`
- **method** `IntList getBlackboardBlockTypeSets()`  
  _public_
- **method** `IntSet getBlackboardEntityEventSet(@Nonnull EntityEventType type)`  
  _public_
- **method** `IntSet> getBlackboardEntityEventSets()`
- **method** `BlockTypeView getBlockTypeBlackboardView(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean getCanCauseDamage(@Nonnull Ref<EntityStore> attackerRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getCanCauseDamage(attackerRef, componentAccessor)`
- **method** `NPCEntity> getComponentType()`
- **ctor** `getComponentType(NPCEntity.class)`
- **method** `float getCurrentHorizontalSpeedMultiplier(@Nullable Ref<EntityStore> ref, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `DamageData getDamageData()`  
  _public_
- **ctor** `getDebugFlags()`
- **method** `double getDespawnTime()`  
  _public_
- **method** `int getEnvironment()`  
  _public_
- **ctor** `getHorizontalSpeedMultiplier()`
- **method** `double getHoverHeight()`  
  _public_
- **method** `float getHoverPhase()`  
  _public_
- **ctor** `getId()`
- **ctor** `getIndex(s)`
- **ctor** `getIndex(s)`
- **ctor** `getInitiator()`
- **ctor** `getInitiator()`
- **method** `float getLeashHeading()`  
  _public_
- **method** `float getLeashPitch()`  
  _public_
- **method** `Vector3d getLeashPoint()`  
  _public_
- **method** `int getLegacyWorldgenId()`  
  _public_
- **ctor** `getModel()`
- **ctor** `getModel()`
- **ctor** `getName(spawnRoleIndex)`
- **method** `String getNPCTypeId()`  
  _public_
- **method** `int getNPCTypeIndex()`  
  _public_
- **method** `Vector3d getOldPosition()`  
  _public_
- **ctor** `getOrDefault(type, null)`
- **ctor** `getOrDefault(type, null)`
- **method** `PathManager getPathManager()`  
  _public_
- **ctor** `getPitch()`
- **method** `Role getRole()`  
  _public_
- **method** `EnumSet<RoleDebugFlags> getRoleDebugFlags()`  
  _public_
- **method** `int getRoleIndex()`  
  _public_
- **method** `String getRoleName()`  
  _public_
- **method** `int getSpawnConfiguration()`  
  _public_
- **method** `Instant getSpawnInstant()`  
  _public_
- **method** `int getSpawnRoleIndex()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getView(BlockTypeView.class, ref, componentAccessor)`
- **ctor** `getView(BlockEventView.class, ref, componentAccessor)`
- **ctor** `getView(EntityEventView.class, ref, componentAccessor)`
- **ctor** `getYaw()`
- **ctor** `if(modelComponent != null)`
- **ctor** `if(activeAnimationComponent == null)`
- **ctor** `if(this.isDespawning)`
- **ctor** `if(spawnRoleIndex == Integer.MIN_VALUE)`
- **ctor** `if(this.blackboardBlockTypeSets != null)`
- **ctor** `if(this.blackboardBlockChangeSets != null)`
- **ctor** `if(this.blackboardEntityEventSets != null)`
- **ctor** `if(isPlayer)`
- **ctor** `if(isPlayer)`
- **ctor** `if(support != null)`
- **ctor** `if(spawnConfigurationIndex == Integer.MIN_VALUE)`
- **ctor** `if(name == null)`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(ref == null || componentAccessor == null)`
- **ctor** `if(effect != null)`
- **ctor** `if(applicationEffects != null)`
- **method** `new IllegalArgumentException("setSpawnConfiguration: Cannot find spawn configuration name for index: " + spawnConfigurationIndex)`
- **method** `new IllegalArgumentException("Appearance can't be changed to empty")`
- **method** `void initBlockChangeBlackboardView(@Nonnull Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void initBlockTypeBlackboardView(@Nonnull Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `initialiseEntity(ref, this)`
- **ctor** `initialiseEntity(ref, this)`
- **ctor** `initialiseEntity(ref, this)`
- **method** `void invalidateCachedHorizontalSpeedMultiplier()`  
  _public_
- **method** `boolean isDespawning()`  
  _public_
- **ctor** `isEmpty()`
- **method** `boolean isPlayingDespawnAnim()`  
  _public_
- **method** `boolean isReserved()`  
  _public_
- **method** `boolean isReservedBy(@Nonnull UUID playerUUID)`  
  _public_
- **ctor** `log("Missing active animation component for entity: %s", this.roleName)`
- **ctor** `log("Role '%s': Cannot find model '%s'", npcComponent.roleName, name)`
- **method** `void notifyBlockChange(@Nonnull BlockEventType type, @Nonnull EventNotification notification)`  
  _public_
- **method** `void notifyEntityEvent(@Nonnull EntityEventType type, @Nonnull EntityEventNotification notification)`  
  _public_
- **method** `public NPCEntity()`
- **method** `public NPCEntity(@Nonnull World world)`
- **method** `void onFlockSetState(@Nonnull Ref<EntityStore> ref, @Nonnull String state, @Nullable String subState, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void onFlockSetTarget(@Nonnull String targetSlot, @Nonnull Ref<EntityStore> target)`  
  _public_
- **method** `new PathManager()`
- **method** `void playAnimation(@Nonnull Ref<EntityStore> ref, @Nonnull AnimationSlot animationSlot, @Nullable String animationId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `playAnimation(ref, animationSlot, animationId, componentAccessor)`
- **ctor** `postMessage(type, notification, this.reference, store)`
- **ctor** `put(type, sets)`
- **ctor** `put(type, sets)`
- **ctor** `randomRange(1.0F, 5.0F)`
- **ctor** `remove(playerUUID)`
- **method** `BlockTypeView removeBlockTypeBlackboardView()`  
  _public_
- **method** `void removeReservation(@Nonnull UUID playerUUID)`  
  _public_
- **method** `boolean requiresLeashPosition()`  
  _public_
- **ctor** `requiresLeashPosition()`
- **ctor** `reset()`
- **ctor** `saveLeashBlockType()`
- **method** `void saveLeashBlockType()`  
  _public_
- **method** `void saveLeashInformation(@Nonnull Vector3d position, @Nonnull Vector3f rotation)`  
  _public_
- **method** `boolean setAppearance(@Nonnull Ref<EntityStore> ref, @Nonnull String name, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `setAppearance(ref, modelAsset, componentAccessor)`
- **method** `void setAppearance(@Nonnull Ref<EntityStore> ref, @Nonnull ModelAsset modelAsset, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setDebugFlags(flags)`
- **method** `void setDespawnAnimationRemainingSeconds(float seconds)`  
  _public_
- **method** `void setDespawnCheckRemainingSeconds(float seconds)`  
  _public_
- **method** `void setDespawning(boolean despawning)`  
  _public_
- **method** `void setDespawnRemainingSeconds(float seconds)`  
  _public_
- **method** `void setDespawnTime(float time)`  
  _public_
- **method** `void setEnvironment(int env)`  
  _public_
- **method** `void setHoverHeight(double hoverHeight)`  
  _public_
- **method** `void setHoverPhase(float hoverPhase)`  
  _public_
- **method** `void setInitialModelScale(float scale)`  
  _public_
- **method** `void setInventorySize(int hotbarCapacity, int inventoryCapacity, int offHandCapacity)`  
  _public_
- **method** `void setLeashHeading(float leashHeading)`  
  _public_
- **method** `void setLeashPitch(float leashPitch)`  
  _public_
- **method** `void setLeashPoint(@Nonnull Vector3d leashPoint)`  
  _public_
- **ctor** `setMarkedTarget(targetSlot, target)`
- **ctor** `setPlayingAnimation(animationSlot, animationId)`
- **method** `void setPlayingDespawnAnim(boolean playingDespawnAnim)`  
  _public_
- **method** `void setRole(Role role)`  
  _public_
- **method** `void setRoleDebugFlags(@Nonnull EnumSet<RoleDebugFlags> flags)`  
  _public_
- **method** `void setRoleIndex(int roleIndex)`  
  _public_
- **method** `void setRoleName(String roleName)`  
  _public_
- **method** `void setSpawnConfiguration(int spawnConfigurationIndex)`  
  _public_
- **method** `void setSpawnInstant(@Nonnull Instant spawned)`  
  _public_
- **method** `void setSpawnRoleIndex(int spawnRoleIndex)`  
  _public_
- **ctor** `setState(ref, state, subState, componentAccessor)`
- **method** `void setToDespawn()`  
  _public_
- **method** `void storeTickStartPosition(@Nonnull Vector3d position)`  
  _public_
- **ctor** `super(world)`
- **method** `boolean tickDespawnAnimationRemainingSeconds(float dt)`  
  _public_
- **method** `boolean tickDespawnCheckRemainingSeconds(float dt)`  
  _public_
- **method** `boolean tickDespawnRemainingSeconds(float dt)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `boolean updateSpawnTrackingState(boolean newState)`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`

