# server/npc/systems/BalancingInitialisationSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/BalancingInitialisationSystem.java`

## Types

### class `BalancingInitialisationSystem`

```java
public class BalancingInitialisationSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `EntityStatType asset`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntityStatMap entityStatMapComponent`
- `EntityStatMap> entityStatMapComponentType`
- `String HEALTH_STAT_INDEX`  
  _final_
- `int initialMaxHealth`
- `StaticModifier modifier`
- `String NPC_MAX_MODIFIER`  
  _final_
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Role role`
- `int statIndex`

#### Methods / Constructors

- **ctor** `getAsset(statIndex)`
- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponent(this.entityStatMapComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getIndex("Health")`
- **ctor** `getInitialMaxHealth()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `maximizeStatValue(statIndex)`
- **ctor** `of(new ComponentType[] { this.npcComponentType, this.entityStatMapComponentType })`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

