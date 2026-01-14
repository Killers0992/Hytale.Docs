# server/flock/decisionmaker/conditions/FlockSizeCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/decisionmaker/conditions/FlockSizeCondition.java`

## Types

### class `FlockSizeCondition`

```java
public class FlockSizeCondition extends ScaledCurveCondition /* */
```

#### Fields

- `BuilderCodec<FlockSizeCondition> CODEC`  
  _final_
- `Ref<EntityStore> flockReference`
- `FlockMembership membership`
- `NPCEntity self`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getFlockRef()`
- **method** `double getInput(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, @Nonnull CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **ctor** `size()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

