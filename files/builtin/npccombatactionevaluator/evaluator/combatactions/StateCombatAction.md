# builtin/npccombatactionevaluator/evaluator/combatactions/StateCombatAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/evaluator/combatactions/StateCombatAction.java`

## Types

### class `StateCombatAction`

```java
public class StateCombatAction extends CombatActionOption /* */
```

#### Fields

- `BuilderCodec<StateCombatAction> CODEC`  
  _final_
- `HytaleLogger.Api ctx`
- `return false`
- `Ref<EntityStore> ref`
- `String state`  
  _protected_
- `String subState`  
  _protected_

#### Methods / Constructors

- **ctor** `at(Level.FINEST)`
- **ctor** `build()`
- **ctor** `clearTimeout()`
- **ctor** `completeCurrentAction(true, true)`
- **method** `void execute(int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, CommandBuffer<EntityStore> commandBuffer, @Nonnull Role role, @Nonnull CombatActionEvaluator evaluator, ValueStore valueStore)`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `String getState()`  
  _public_
- **method** `String getSubState()`  
  _public_
- **method** `boolean isBasicAttackAllowed(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, CommandBuffer<EntityStore> commandBuffer, CombatActionEvaluator evaluator)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

