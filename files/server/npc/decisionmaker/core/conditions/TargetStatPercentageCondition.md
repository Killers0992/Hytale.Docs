# server/npc/decisionmaker/core/conditions/TargetStatPercentageCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/TargetStatPercentageCondition.java`

## Types

### class `TargetStatPercentageCondition`

```java
public class TargetStatPercentageCondition extends CurveCondition /* */
```

#### Fields

- `BuilderCodec<TargetStatPercentageCondition> CODEC`  
  _final_
- `EntityStatMap entityStatMapComponent`
- `String stat`  
  _protected_
- `int statIndex`  
  _protected_

#### Methods / Constructors

- **ctor** `asPercentage()`
- **ctor** `build()`
- **method** `double getNormalisedInput(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, @Nullable Ref<EntityStore> target, @Nonnull CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

