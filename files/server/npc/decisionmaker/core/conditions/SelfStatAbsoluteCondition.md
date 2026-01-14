# server/npc/decisionmaker/core/conditions/SelfStatAbsoluteCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/SelfStatAbsoluteCondition.java`

## Types

### class `SelfStatAbsoluteCondition`

```java
public class SelfStatAbsoluteCondition extends ScaledCurveCondition /* */
```

#### Fields

- `BuilderCodec<SelfStatAbsoluteCondition> CODEC`  
  _final_
- `EntityStatMap entityStatMapComponent`
- `String stat`  
  _protected_
- `int statIndex`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `double getInput(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

