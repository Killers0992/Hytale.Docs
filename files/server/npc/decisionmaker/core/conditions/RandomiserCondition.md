# server/npc/decisionmaker/core/conditions/RandomiserCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/RandomiserCondition.java`

## Types

### class `RandomiserCondition`

```java
public class RandomiserCondition extends Condition /* */
```

#### Fields

- `BuilderCodec<RandomiserCondition> CODEC`  
  _final_
- `double maxValue`  
  _protected_
- `double minValue`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `double calculateUtility(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _public_
- **method** `int getSimplicity()`  
  _public_
- **ctor** `nextDouble(this.minValue, this.maxValue)`

