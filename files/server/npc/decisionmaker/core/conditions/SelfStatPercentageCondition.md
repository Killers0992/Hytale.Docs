# server/npc/decisionmaker/core/conditions/SelfStatPercentageCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/SelfStatPercentageCondition.java`

## Types

### class `SelfStatPercentageCondition`

```java
public class SelfStatPercentageCondition extends CurveCondition /* */
```

#### Fields

- `BuilderCodec<SelfStatPercentageCondition> CODEC`  
  _final_
- `EntityStatMap entityStatMapComponent`
- `String stat`  
  _protected_
- `int statIndex`  
  _protected_

#### Methods / Constructors

- **ctor** `asPercentage()`
- **ctor** `build()`
- **method** `double getNormalisedInput(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

