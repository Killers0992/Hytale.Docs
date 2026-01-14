# server/npc/decisionmaker/core/conditions/base/CurveCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/base/CurveCondition.java`

## Types

### class `CurveCondition`

```java
abstract class CurveCondition extends Condition /* */
```

#### Fields

- `BuilderCodec<CurveCondition> ABSTRACT_CODEC`  
  _final_
- `ResponseCurve curve`
- `int index`
- `double input`
- `String responseCurve`  
  _protected_
- `ResponseCurve.Reference responseCurveReference`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(condition -> { if (condition.responseCurve != null)`
- **ctor** `build()`
- **method** `double calculateUtility(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _public_
- **ctor** `get()`
- **ctor** `getIndex(condition.responseCurve)`
- **ctor** `getNormalisedInput(selfIndex, archetypeChunk, target, commandBuffer, context)`
- **method** `double getNormalisedInput(int paramInt, ArchetypeChunk<EntityStore> paramArchetypeChunk, Ref<EntityStore> paramRef, CommandBuffer<EntityStore> paramCommandBuffer, EvaluationContext paramEvaluationContext)`  
  _abstract_
- **method** `String getResponseCurve()`  
  _public_
- **method** `int getSimplicity()`  
  _public_
- **method** `new IllegalStateException("No such response curve asset: " + this.responseCurve)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

