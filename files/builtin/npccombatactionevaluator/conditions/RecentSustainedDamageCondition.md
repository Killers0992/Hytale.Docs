# builtin/npccombatactionevaluator/conditions/RecentSustainedDamageCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/conditions/RecentSustainedDamageCondition.java`

## Types

### class `RecentSustainedDamageCondition`

```java
public class RecentSustainedDamageCondition extends ScaledCurveCondition
```

#### Fields

- `BuilderCodec<RecentSustainedDamageCondition> CODEC`  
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
- **ctor** `getRecentDamage()`
- **method** `void setupNPC(@Nonnull Holder<EntityStore> holder)`  
  _public_

