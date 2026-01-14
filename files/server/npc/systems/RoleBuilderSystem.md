# server/npc/systems/RoleBuilderSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/RoleBuilderSystem.java`

## Types

### class `RoleBuilderSystem`

```java
public class RoleBuilderSystem extends HolderSystem<EntityStore>
```

#### Fields

- `String appearance`
- `Archetype<EntityStore> archetype`
- `Object2IntMap<String> beaconSlotMappings`
- `BeaconSupport beaconSupport`
- `BuilderInfo builderInfo`
- `BuilderSupport builderSupport`
- `Component<EntityStore>> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `boolean fromPrefab`
- `int i`
- `int i`
- `Interactions interactionsComponent`
- `ModelAsset modelAsset`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `NPCBlockEventSupport npcBlockEventSupport`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `NPCEntityEventSupport npcEntityEventSupport`
- `EventSlotMapper<BlockEventType> npcEventSlotMapper`
- `EventSlotMapper<EntityEventType> npcEventSlotMapper`
- `NPCPlugin npcPlugin`
- `PersistentModel> persistentModelComponentType`
- `PlayerBlockEventSupport playerBlockEventSupport`
- `PlayerEntityEventSupport playerEntityEventSupport`
- `EventSlotMapper<BlockEventType> playerEventSlotMapper`
- `EventSlotMapper<EntityEventType> playerEventSlotMapper`
- `Query<EntityStore> query`  
  _final_
- `Role role`
- `Builder<Role> roleBuilder`
- `int roleIndex`
- `String roleName`
- `Message roleNameMessage`
- `float scale`
- `Model scaledModel`
- `IntSet sets`
- `IntSet sets`
- `boolean spawnedOrPrefab`
- `SpawnEffect spawnEffect`
- `StateEvaluator stateEvaluator`
- `Tickable[] timers`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `BlockEventType type`
- `ValueStore.Builder valueStoreBuilder`

#### Methods / Constructors

- **ctor** `addBlackboardBlockChangeSets(type, sets)`
- **ctor** `addBlackboardEntityEventSets(type, sets)`
- **ctor** `allocateTimers()`
- **method** `new BeaconSupport()`
- **ctor** `buildRole(roleBuilder, builderInfo, builderSupport, roleIndex)`
- **ctor** `catch(SkipSentryException e)`
- **ctor** `createScaledModel(modelAsset, scale)`
- **ctor** `fail(holder)`
- **ctor** `fail(holder)`
- **ctor** `fail(holder)`
- **ctor** `fail(holder)`
- **ctor** `fail(holder)`
- **ctor** `fail(holder)`
- **method** `void fail(@Nonnull Holder<EntityStore> holder)`  
  _private_
- **ctor** `for(int i = 0; i < BlockEventType.VALUES.length; i++)`
- **ctor** `for(EntityEventType type : EntityEventType.VALUES)`
- **ctor** `for(int i = archetype.getMinIndex()`
- **ctor** `generateRandomScale()`
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `getAppearanceName()`
- **ctor** `getArchetype()`
- **ctor** `getAsset(appearance)`
- **ctor** `getBeaconSlotMappings()`
- **ctor** `getBlockChangeSets(type)`
- **ctor** `getBuilder()`
- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponent(this.modelComponentType)`
- **ctor** `getComponent(this.transformComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEventNPCGroups(type)`
- **ctor** `getIndex(roleName)`
- **ctor** `getNPCBlockEventSlotMapper()`
- **ctor** `getNPCEntityEventSlotMapper()`
- **ctor** `getPlayerBlockEventSlotMapper()`
- **ctor** `getPlayerEntityEventSlotMapper()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRoleIndex()`
- **ctor** `getRoleName()`
- **ctor** `getStateEvaluator()`
- **ctor** `getValueStoreBuilder()`
- **ctor** `if(roleIndex == Integer.MIN_VALUE)`
- **ctor** `if(roleIndex < 0)`
- **ctor** `if(beaconSlotMappings != null)`
- **ctor** `if(playerEventSlotMapper != null)`
- **ctor** `if(npcEventSlotMapper != null)`
- **ctor** `if(sets != null)`
- **ctor** `if(playerEventSlotMapper != null)`
- **ctor** `if(npcEventSlotMapper != null)`
- **ctor** `if(sets != null)`
- **ctor** `if(timers != null)`
- **ctor** `if(stateEvaluator != null)`
- **ctor** `if(valueStoreBuilder != null)`
- **ctor** `if(spawnedOrPrefab)`
- **ctor** `if(modelComponent == null)`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(roleBuilder instanceof SpawnEffect)`
- **ctor** `initialise(beaconSlotMappings)`
- **ctor** `length()`
- **ctor** `log("Reloading nonexistent role %s!", roleName)`
- **ctor** `log("Reloading invalid role %s!", roleName)`
- **method** `new NPCBlockEventSupport()`
- **method** `new NPCEntityEventSupport()`
- **ctor** `of(new ComponentType[] { this.npcComponentType, this.transformComponentType })`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `new PlayerBlockEventSupport()`
- **method** `new PlayerEntityEventSupport()`
- **ctor** `prepareRoleBuilderInfo(roleIndex)`
- **ctor** `removeComponent(componentType)`
- **method** `public RoleBuilderSystem()`
- **ctor** `setInitialModelScale(scale)`
- **ctor** `setInteractionId(InteractionType.Use, "*UseNPC")`
- **ctor** `setRole(role)`
- **ctor** `setRoleIndex(roleIndex)`
- **ctor** `spawned(holder, npcComponent)`

