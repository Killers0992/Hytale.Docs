# server/npc/blackboard/view/combat/CombatViewSystems$EntityRemoved.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/combat/CombatViewSystems$EntityRemoved.java`

## Types

### class `EntityRemoved`

```java
public class EntityRemoved extends HolderSystem<EntityStore> /* */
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

