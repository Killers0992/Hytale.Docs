# builtin/npccombatactionevaluator/conditions/TotalSustainedDamageCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/conditions/TotalSustainedDamageCondition.java`

## Types

### class `TotalSustainedDamageCondition`

```java
public class TotalSustainedDamageCondition extends ScaledCurveCondition
```

#### Fields

- `BuilderCodec<TotalSustainedDamageCondition> CODEC`  
  _final_
- `DamageMemory> DAMAGE_MEMORY_COMPONENT_TYPE`
- `DamageMemory memory`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `ensureComponent(DAMAGE_MEMORY_COMPONENT_TYPE)`
- **ctor** `getComponent(selfIndex, DAMAGE_MEMORY_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `double getInput(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **ctor** `getTotalCombatDamage()`
- **method** `void setupNPC(@Nonnull Holder<EntityStore> holder)`  
  _public_

