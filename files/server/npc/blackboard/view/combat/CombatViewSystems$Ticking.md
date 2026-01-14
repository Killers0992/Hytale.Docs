# server/npc/blackboard/view/combat/CombatViewSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/combat/CombatViewSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends EntityTickingSystem<EntityStore> /* */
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

