# server/npc/decisionmaker/core/conditions/base/SimpleCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/base/SimpleCondition.java`

## Types

### class `SimpleCondition`

```java
abstract class SimpleCondition extends Condition /* */
```

#### Fields

- `BuilderCodec<SimpleCondition> ABSTRACT_CODEC`  
  _final_
- `double falseValue`  
  _protected_
- `double trueValue`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `double calculateUtility(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _public_
- **method** `boolean evaluate(int paramInt, ArchetypeChunk<EntityStore> paramArchetypeChunk, Ref<EntityStore> paramRef, CommandBuffer<EntityStore> paramCommandBuffer, EvaluationContext paramEvaluationContext)`  
  _abstract_
- **method** `int getSimplicity()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

