# server/npc/systems/NPCInteractionSystems$TickHeldInteractionsSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCInteractionSystems$TickHeldInteractionsSystem.java`

## Types

### class `TickHeldInteractionsSystem`

```java
public class TickHeldInteractionsSystem extends EntityTickingSystem<EntityStore> /* */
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

