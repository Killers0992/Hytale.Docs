# server/npc/blackboard/view/combat/CombatViewSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/combat/CombatViewSystems.java`

## Types

### class `CombatViewSystems`

```java
public class CombatViewSystems
```

#### Fields

- `Set<String> attackInteractions`
- `Set<String> blockInteractions`
- `CombatViewSystems.CombatData combatData`
- `CombatViewSystems.CombatData combatData`
- `CombatData combatData`
- `List<InterpretedCombatData> combatData`  
  _final_
- `CombatViewSystems.CombatData> combatDataComponentType`
- `CombatViewSystems.CombatData> combatDataComponentType`
- `CombatViewSystems.CombatData> combatDataComponentType`
- `CombatDataPool combatDataPool`
- `ArrayDeque<InterpretedCombatData> combatDataPool`  
  _final_
- `CombatData data`
- `return data`
- `List<InterpretedCombatData> dataList`
- `List<InterpretedCombatData> dataList`
- `CombatViewSystems.CombatDataPool dataPool`
- `CombatViewSystems.CombatDataPool dataPool`
- `CombatViewSystems.CombatDataPool> dataPoolResourceType`
- `CombatViewSystems.CombatDataPool> dataPoolResourceType`
- `LivingEntity entity`
- `InterpretedCombatData entry`
- `return false`
- `int i`
- `int i`
- `RootInteraction> interactionAssetMap`
- `InteractionManager interactionManager`
- `boolean interpreted`  
  _private_
- `return list`
- `return list`
- `Set<String> meleeInteractions`
- `Set<String> rangedInteractions`
- `String rootId`
- `List<InterpretedCombatData> unmodifiableCombatData`  
  _final_

#### Methods / Constructors

- **ctor** `add(entry)`
- **ctor** `clear()`
- **ctor** `clearCombatData(combatData, dataPool)`
- **ctor** `clearCombatData(combatData, dataPool)`
- **method** `void clearCombatData(@Nonnull CombatData combatData, @Nonnull CombatDataPool dataPool)`  
  _static_
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `new CombatData()`
- **method** `public CombatDataPool()`
- **method** `new CombatDataPool()`
- **method** `public Ensure(ComponentType<EntityStore, CombatViewSystems.CombatData> combatDataComponentType)`
- **ctor** `ensureComponent(this.combatDataComponentType)`
- **method** `public EntityRemoved(ComponentType<EntityStore, CombatViewSystems.CombatData> combatDataComponentType, ResourceType<EntityStore, CombatViewSystems.CombatDataPool> dataPoolResourceType)`
- **ctor** `for(int i = 0; i < dataList.size()`
- **ctor** `for(int i = 0; i < this.combatData.size()`
- **ctor** `getAssetMap()`
- **method** `List<InterpretedCombatData> getCombatData(@Nonnull Ref<EntityStore> reference)`  
  _static_
- **ctor** `getCombatDataComponentType()`
- **ctor** `getCombatDataPoolResourceType()`
- **ctor** `getComponent(this.combatDataComponentType)`
- **ctor** `getComponent(index, this.combatDataComponentType)`
- **method** `CombatData> getComponentType()`
- **ctor** `getEmptyCombatData()`
- **method** `InterpretedCombatData getEmptyCombatData()`  
  _public_
- **ctor** `getId()`
- **ctor** `getKeysForTag(CombatSupport.ATTACK_TAG_INDEX)`
- **ctor** `getKeysForTag(CombatSupport.MELEE_TAG_INDEX)`
- **ctor** `getKeysForTag(CombatSupport.RANGED_TAG_INDEX)`
- **ctor** `getKeysForTag(CombatSupport.BLOCK_TAG_INDEX)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.dataPoolResourceType)`
- **ctor** `getResource(this.dataPoolResourceType)`
- **method** `CombatDataPool> getResourceType()`
- **ctor** `if(combatData.interpreted)`
- **method** `new InterpretedCombatData()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `poll()`
- **ctor** `push(combatData)`
- **method** `void releaseCombatData(@Nonnull InterpretedCombatData combatData)`  
  _public_
- **ctor** `setAttack(rootId)`
- **ctor** `setCharging(interaction instanceof com.hypixel.hytale.server.core.modules.interaction.interaction.config.client.ChargingInteraction)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(ComponentType<EntityStore, CombatViewSystems.CombatData> combatDataComponentType, ResourceType<EntityStore, CombatViewSystems.CombatDataPool> dataPoolResourceType)`
- **ctor** `unmodifiableList(this.combatData)`

### class `Ensure`

```java
static class Ensure extends HolderSystem<EntityStore>
```

#### Fields

- `CombatViewSystems.CombatData> combatDataComponentType`

#### Methods / Constructors

- **method** `public Ensure(ComponentType<EntityStore, CombatViewSystems.CombatData> combatDataComponentType)`
- **ctor** `ensureComponent(this.combatDataComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `EntityRemoved`

```java
static class EntityRemoved extends HolderSystem<EntityStore> /* */
```

#### Fields

- `CombatViewSystems.CombatData combatData`
- `CombatViewSystems.CombatData> combatDataComponentType`
- `CombatViewSystems.CombatDataPool dataPool`
- `CombatViewSystems.CombatDataPool> dataPoolResourceType`

#### Methods / Constructors

- **ctor** `clearCombatData(combatData, dataPool)`
- **method** `public EntityRemoved(ComponentType<EntityStore, CombatViewSystems.CombatData> combatDataComponentType, ResourceType<EntityStore, CombatViewSystems.CombatDataPool> dataPoolResourceType)`
- **ctor** `getComponent(this.combatDataComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.dataPoolResourceType)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<EntityStore>
```

#### Fields

- `CombatViewSystems.CombatData combatData`
- `CombatViewSystems.CombatData> combatDataComponentType`
- `CombatViewSystems.CombatDataPool dataPool`
- `CombatViewSystems.CombatDataPool> dataPoolResourceType`
- `return false`

#### Methods / Constructors

- **ctor** `clearCombatData(combatData, dataPool)`
- **ctor** `getComponent(index, this.combatDataComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.dataPoolResourceType)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(ComponentType<EntityStore, CombatViewSystems.CombatData> combatDataComponentType, ResourceType<EntityStore, CombatViewSystems.CombatDataPool> dataPoolResourceType)`

### class `CombatData`

```java
static class CombatData implements Component<EntityStore>
```

#### Fields

- `List<InterpretedCombatData> combatData`  
  _final_
- `CombatData data`
- `return data`
- `int i`
- `boolean interpreted`  
  _private_
- `List<InterpretedCombatData> unmodifiableCombatData`  
  _final_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new CombatData()`
- **ctor** `for(int i = 0; i < this.combatData.size()`
- **ctor** `getCombatDataComponentType()`
- **method** `CombatData> getComponentType()`
- **method** `new ObjectArrayList()`
- **ctor** `unmodifiableList(this.combatData)`

### class `CombatDataPool`

```java
static class CombatDataPool implements Resource<EntityStore>
```

#### Fields

- `ArrayDeque<InterpretedCombatData> combatDataPool`  
  _final_

#### Methods / Constructors

- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `public CombatDataPool()`
- **method** `new CombatDataPool()`
- **ctor** `getCombatDataPoolResourceType()`
- **method** `InterpretedCombatData getEmptyCombatData()`  
  _public_
- **method** `CombatDataPool> getResourceType()`
- **method** `new InterpretedCombatData()`
- **ctor** `poll()`
- **ctor** `push(combatData)`
- **method** `void releaseCombatData(@Nonnull InterpretedCombatData combatData)`  
  _public_

