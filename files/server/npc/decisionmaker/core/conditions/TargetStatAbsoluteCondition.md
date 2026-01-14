# server/npc/decisionmaker/core/conditions/TargetStatAbsoluteCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/TargetStatAbsoluteCondition.java`

## Types

### class `TargetStatAbsoluteCondition`

```java
public class TargetStatAbsoluteCondition extends ScaledCurveCondition /* */
```

#### Fields

- `BuilderCodec<TargetStatAbsoluteCondition> CODEC`  
  _final_
- `EntityStatMap entityStatsMapComponent`
- `String stat`  
  _protected_
- `int statIndex`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `double getInput(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, @Nullable Ref<EntityStore> target, @Nonnull CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

