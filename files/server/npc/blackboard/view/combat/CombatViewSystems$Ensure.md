# server/npc/blackboard/view/combat/CombatViewSystems$Ensure.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/combat/CombatViewSystems$Ensure.java`

## Types

### class `Ensure`

```java
public class Ensure extends HolderSystem<EntityStore> /* */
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

