# server/npc/systems/PositionCacheSystems$RoleActivateSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/PositionCacheSystems$RoleActivateSystem.java`

## Types

### class `RoleActivateSystem`

```java
public class RoleActivateSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `double influenceRadius`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Role role`
- `StateEvaluator stateEvaluator`
- `StateEvaluator> stateEvaluatorComponentType`

#### Methods / Constructors

- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponent(this.stateEvaluatorComponentType)`
- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getFlockInfluenceRange()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `initialisePositionCache(role, stateEvaluator, influenceRadius)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `reset(false)`
- **method** `public RoleActivateSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType, @Nonnull ComponentType<EntityStore, StateEvaluator> stateEvaluatorComponentType)`
- **ctor** `setupNPC(holder)`

