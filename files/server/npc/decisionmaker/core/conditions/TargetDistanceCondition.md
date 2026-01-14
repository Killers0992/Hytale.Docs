# server/npc/decisionmaker/core/conditions/TargetDistanceCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/TargetDistanceCondition.java`

## Types

### class `TargetDistanceCondition`

```java
public class TargetDistanceCondition extends ScaledCurveCondition /* */
```

#### Fields

- `BuilderCodec<TargetDistanceCondition> CODEC`  
  _final_
- `Vector3d selfPos`
- `TransformComponent selfTransformComponent`
- `Vector3d targetPos`
- `TransformComponent targetTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `distanceTo(targetPos)`
- **ctor** `getComponent(selfIndex, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(target, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `double getInput(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nullable Ref<EntityStore> target, @Nonnull CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **ctor** `getPosition()`
- **ctor** `getPosition()`

