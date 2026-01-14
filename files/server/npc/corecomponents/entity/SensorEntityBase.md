# server/npc/corecomponents/entity/SensorEntityBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/SensorEntityBase.java`

## Types

### class `SensorEntityBase`

```java
abstract class SensorEntityBase extends SensorWithEntityFilters
```

#### Fields

- `boolean allowDetection`
- `boolean autoUnlockTarget`  
  _final_
- `ISensorEntityCollector collector`  
  _final_
- `DeathComponent> DEATH_COMPONENT_TYPE`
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
- `GameMode gameMode`
- `Ref<EntityStore> ignoredEntity`
- `int ignoredTargetSlot`  
  _final_
- `int lockedTargetSlot`  
  _final_
- `boolean lockOnTarget`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `boolean match`
- `double minRange`  
  _final_
- `Ref<EntityStore> npc`
- `NPCEntity> NPC_COMPONENT_TYPE`
- `NPCEntity npcComponent`
- `IEntityByPriorityFilter npcPrioritiser`  
  _protected_
- `return null`
- `return null`
- `boolean onlyLockedTarget`  
  _final_
- `int ownRole`  
  _protected_
- `Player> PLAYER_COMPONENT_TYPE`
- `Player playerComponent`
- `IEntityByPriorityFilter playerPrioritiser`  
  _protected_
- `PlayerSettings playerSettingsComponent`
- `Vector3d pos`
- `Vector3d position`
- `EntityPositionProvider positionProvider`  
  _final_
- `ISensorEntityPrioritiser prioritiser`  
  _final_
- `double range`  
  _final_
- `Ref<EntityStore> ref1`
- `double squaredDistance`
- `Ref<EntityStore> target`
- `return target`
- `return target`
- `Ref<EntityStore> targetRef`
- `TransformComponent targetTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `return true`
- `boolean useProjectedDistance`  
  _final_

#### Methods / Constructors

- **ctor** `cleanup()`
- **ctor** `cleanup()`
- **ctor** `cleanup()`
- **ctor** `cleanup()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearMarkedEntity(this.lockedTargetSlot)`
- **method** `void done()`  
  _public_
- **method** `new EntityPositionProvider()`
- **method** `return filterEntity(ref, targetRef, role, store)`
- **method** `boolean filterEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `boolean filterEntityWithRange(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Vector3d position, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `filterLockedEntity(ref, position, role, store)`
- **method** `Ref<EntityStore> filterLockedEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `return filterPrioritisedEntity(ref, targetRef, role, store, this.playerPrioritiser)`
- **method** `return filterPrioritisedEntity(ref, targetRef, role, store, this.npcPrioritiser)`
- **method** `boolean filterPrioritisedEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store, @Nonnull IEntityByPriorityFilter playerPrioritiser)`  
  _protected_
- **method** `boolean filterPrioritisedNPC(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `boolean filterPrioritisedPlayer(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `findPlayerOrEntity(ref, position, role, store)`
- **ctor** `findPlayerOrEntity(ref, position, role, store)`
- **method** `Ref<EntityStore> findPlayerOrEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `forEnclosingClass()`
- **ctor** `getCollector(builderSupport)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, NPC_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getGameMode()`
- **ctor** `getHighestPriorityTarget()`
- **ctor** `getHighestPriorityTarget()`
- **ctor** `getIgnoredTargetSlot(builderSupport)`
- **ctor** `getLockedTargetSlot(builderSupport)`
- **ctor** `getMinRange(builderSupport)`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRange(builderSupport)`
- **ctor** `getRoleIndex()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getSquaredDistance(position, pos, this.useProjectedDistance)`
- **ctor** `if(this.ignoredTargetSlot == Integer.MIN_VALUE || this.ignoredTargetSlot != this.lockedTargetSlot)`
- **ctor** `if(ref1 != null)`
- **ctor** `if(this.onlyLockedTarget)`
- **ctor** `if(targetRef == null)`
- **ctor** `if(this.autoUnlockTarget)`
- **ctor** `if(playerComponent != null)`
- **ctor** `if(gameMode == GameMode.Creative)`
- **ctor** `if(!allowDetection)`
- **ctor** `if(squaredDistance < this.minRange * this.minRange || squaredDistance > this.range * this.range)`
- **ctor** `if(match)`
- **ctor** `if(npc == null)`
- **method** `else if(player == null)`
- **ctor** `init(role)`
- **ctor** `init(role)`
- **method** `void initialisePrioritiser()`  
  _protected_
- **ctor** `isAutoUnlockTarget(builderSupport)`
- **method** `boolean isExcludingOwnType()`  
  _protected_
- **method** `boolean isGetNPCs()`  
  _abstract_
- **method** `boolean isGetPlayers()`  
  _abstract_
- **ctor** `isLockOnTarget(builderSupport)`
- **ctor** `isOnlyLockedTarget(builderSupport)`
- **ctor** `isUseProjectedDistance(builderSupport)`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **ctor** `loaded(role)`
- **ctor** `loaded(role)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `return matchesFilters(ref, targetRef, role, store)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `pickTarget(ref, role, position, player, npc, this.useProjectedDistance, store)`
- **method** `void registerWithSupport(@Nonnull Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **ctor** `registerWithSupport(role)`
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **ctor** `removed(role)`
- **ctor** `removed(role)`
- **ctor** `requireEntityDistanceSorted(this.range)`
- **ctor** `requirePlayerDistanceSorted(this.range)`
- **method** `public SensorEntityBase(@Nonnull BuilderSensorEntityBase builder, ISensorEntityPrioritiser prioritiser, @Nonnull BuilderSupport builderSupport)`
- **ctor** `setMarkedEntity(this.lockedTargetSlot, targetRef)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **ctor** `spawned(role)`
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **ctor** `teleported(role, from, to)`
- **ctor** `teleported(role, from, to)`
- **ctor** `test(ref, targetRef, store)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`
- **ctor** `unloaded(role)`
- **ctor** `unloaded(role)`

