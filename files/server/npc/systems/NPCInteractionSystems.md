# server/npc/systems/NPCInteractionSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCInteractionSystems.java`

## Types

### class `NPCInteractionSystems`

```java
public class NPCInteractionSystems
```

#### Fields

- `ItemContainer armorInventory`
- `short i`
- `InteractionManager interactionManager`
- `InteractionManager> interactionManagerComponentType`
- `Inventory inventory`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `NPCEntity> npcEntityComponentType`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **method** `public AddSimulationManagerSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcEntityComponentType)`
- **ctor** `for(i = 0; i < armorInventory.getCapacity()`
- **ctor** `getArmor()`
- **ctor** `getComponent(this.npcEntityComponentType)`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(index, this.interactionManagerComponentType)`
- **ctor** `getInteractionManagerComponent()`
- **ctor** `getInventory()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickHeldInteractionsSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcEntityComponentType)`
- **ctor** `tryRunHeldInteraction(ref, commandBuffer, InteractionType.Held)`
- **ctor** `tryRunHeldInteraction(ref, commandBuffer, InteractionType.HeldOffhand)`
- **ctor** `tryRunHeldInteraction(ref, commandBuffer, InteractionType.Equipped, i)`

### class `AddSimulationManagerSystem`

```java
static class AddSimulationManagerSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `NPCEntity npcComponent`
- `NPCEntity> npcEntityComponentType`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `public AddSimulationManagerSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcEntityComponentType)`
- **ctor** `getComponent(this.npcEntityComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `TickHeldInteractionsSystem`

```java
static class TickHeldInteractionsSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `ItemContainer armorInventory`
- `short i`
- `InteractionManager interactionManager`
- `InteractionManager> interactionManagerComponentType`
- `Inventory inventory`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `for(i = 0; i < armorInventory.getCapacity()`
- **ctor** `getArmor()`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(index, this.interactionManagerComponentType)`
- **ctor** `getInteractionManagerComponent()`
- **ctor** `getInventory()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickHeldInteractionsSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcEntityComponentType)`
- **ctor** `tryRunHeldInteraction(ref, commandBuffer, InteractionType.Held)`
- **ctor** `tryRunHeldInteraction(ref, commandBuffer, InteractionType.HeldOffhand)`
- **ctor** `tryRunHeldInteraction(ref, commandBuffer, InteractionType.Equipped, i)`

