# builtin/npccombatactionevaluator/evaluator/combatactions/BasicAttackTargetCombatAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/evaluator/combatactions/BasicAttackTargetCombatAction.java`

## Types

### class `BasicAttackTargetCombatAction`

```java
public class BasicAttackTargetCombatAction extends CombatActionOption /* */
```

#### Fields

- `double BASIC_ATTACK_DISTANCE_OFFSET`  
  _final_
- `CombatActionEvaluatorConfig.BasicAttacks basicAttacks`
- `BuilderCodec<BasicAttackTargetCombatAction> CODEC`  
  _final_
- `HytaleLogger.Api ctx`
- `return false`
- `NPCEntity npcComponent`
- `int offhandSlot`  
  _protected_
- `double range`
- `return true`
- `int weaponSlot`  
  _protected_

#### Methods / Constructors

- **ctor** `at(Level.FINEST)`
- **ctor** `build()`
- **method** `boolean cancelBasicAttackOnSelect()`  
  _public_
- **ctor** `clearTimeout()`
- **ctor** `completeCurrentAction(true, false)`
- **method** `void execute(int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, CommandBuffer<EntityStore> commandBuffer, Role role, @Nonnull CombatActionEvaluator evaluator, @Nonnull ValueStore valueStore)`  
  _public_
- **ctor** `getCurrentBasicAttackSet()`
- **ctor** `if(basicAttacks != null)`
- **method** `boolean isBasicAttackAllowed(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, CommandBuffer<EntityStore> commandBuffer, CombatActionEvaluator evaluator)`  
  _public_

