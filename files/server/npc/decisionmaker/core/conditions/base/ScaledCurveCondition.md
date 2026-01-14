# server/npc/decisionmaker/core/conditions/base/ScaledCurveCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/base/ScaledCurveCondition.java`

## Types

### class `ScaledCurveCondition`

```java
abstract class ScaledCurveCondition extends Condition /* */
```

#### Fields

- `BuilderCodec<ScaledCurveCondition> ABSTRACT_CODEC`  
  _final_
- `double input`
- `ScaledResponseCurve responseCurve`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `double calculateUtility(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _public_
- **ctor** `computeY(input)`
- **ctor** `getInput(selfIndex, archetypeChunk, target, commandBuffer, context)`
- **method** `double getInput(int paramInt, ArchetypeChunk<EntityStore> paramArchetypeChunk, Ref<EntityStore> paramRef, CommandBuffer<EntityStore> paramCommandBuffer, EvaluationContext paramEvaluationContext)`  
  _abstract_
- **method** `ScaledResponseCurve getResponseCurve()`  
  _public_
- **method** `int getSimplicity()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

