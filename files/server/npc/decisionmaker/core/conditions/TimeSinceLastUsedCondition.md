# server/npc/decisionmaker/core/conditions/TimeSinceLastUsedCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/TimeSinceLastUsedCondition.java`

## Types

### class `TimeSinceLastUsedCondition`

```java
public class TimeSinceLastUsedCondition extends ScaledCurveCondition /* */
```

#### Fields

- `BuilderCodec<TimeSinceLastUsedCondition> CODEC`  
  _final_
- `long interval`

#### Methods / Constructors

- **ctor** `build()`
- **method** `double getInput(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, @Nonnull EvaluationContext context)`  
  _protected_
- **ctor** `getLastUsedNanos()`

