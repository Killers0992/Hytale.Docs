# builtin/npccombatactionevaluator/NPCCombatActionEvaluatorPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/NPCCombatActionEvaluatorPlugin.java`

## Types

### class `NPCCombatActionEvaluatorPlugin`

```java
public class NPCCombatActionEvaluatorPlugin extends JavaPlugin
```

#### Fields

- `String CAE_MARKED_TARGET_SLOT`  
  _final_
- `String CAE_MAX_RANGE_PARAMETER`  
  _final_
- `String CAE_MIN_RANGE_PARAMETER`  
  _final_
- `String CAE_POSITIONING_ANGLE_PARAMETER`  
  _final_
- `CombatActionEvaluator> combatActionEvaluatorComponentType`
- `CombatActionEvaluatorSystems.CombatConstructionData> combatConstructionDataComponentType`
- `DamageMemory> damageMemoryComponentType`
- `return instance`
- `NPCCombatActionEvaluatorPlugin instance`  
  _static_
- `TargetMemory> targetMemoryComponentType`

#### Methods / Constructors

- **method** `NPCCombatActionEvaluatorPlugin get()`  
  _static_
- **method** `CombatActionEvaluator> getCombatActionEvaluatorComponentType()`
- **method** `CombatActionEvaluatorSystems.CombatConstructionData> getCombatConstructionDataComponentType()`
- **method** `DamageMemory> getDamageMemoryComponentType()`
- **method** `TargetMemory> getTargetMemoryComponentType()`
- **method** `public NPCCombatActionEvaluatorPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `register("CombatActionEvaluator", CombatBalanceAsset.class, CombatBalanceAsset.CODEC)`
- **ctor** `register("RecentSustainedDamage", RecentSustainedDamageCondition.class, RecentSustainedDamageCondition.CODEC)`
- **ctor** `register("TotalSustainedDamage", TotalSustainedDamageCondition.class, TotalSustainedDamageCondition.CODEC)`
- **ctor** `register("KnownTargetCount", TargetMemoryCountCondition.class, TargetMemoryCountCondition.CODEC)`
- **ctor** `registerComponent(CombatActionEvaluatorSystems.CombatConstructionData.class, CombatConstructionData::new)`
- **ctor** `registerComponent(DamageMemory.class, DamageMemory::new)`
- **ctor** `registerCoreComponentType("AddToHostileTargetMemory", com.hypixel.hytale.builtin.npccombatactionevaluator.corecomponents.builders.BuilderActionAddToTargetMemory::new)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `new UnsupportedOperationException("Not implemented")`
- **method** `new UnsupportedOperationException("Not implemented")`

