# builtin/npccombatactionevaluator/CombatActionEvaluatorSystems$OnAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/CombatActionEvaluatorSystems$OnAdded.java`

## Types

### class `OnAdded`

```java
public class OnAdded extends HolderSystem<EntityStore> /* */
```

#### Fields

- `BalanceAsset balancingAsset`
- `CombatBalanceAsset combatBalance`
- `CombatActionEvaluatorSystems.CombatConstructionData> combatConstructionDataComponentType`
- `NPCEntity> componentType`
- `CombatActionEvaluatorSystems.CombatConstructionData constructionData`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `CombatActionEvaluator evaluator`
- `Query<EntityStore> query`  
  _final_
- `Role role`

#### Methods / Constructors

- **ctor** `addExternalPositionCacheRegistration(evaluator::setupNPC)`
- **ctor** `getComponent(this.combatConstructionDataComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `if(balancingAsset instanceof CombatBalanceAsset)`
- **method** `public OnAdded(ComponentType<EntityStore, CombatActionEvaluatorSystems.CombatConstructionData> combatConstructionDataComponentType)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `removeComponent(this.combatConstructionDataComponentType)`
- **ctor** `requireNonNull(evaluator)`
- **ctor** `setupNPC(holder)`

