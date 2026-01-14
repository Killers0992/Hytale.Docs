# server/npc/decisionmaker/core/conditions/LineOfSightCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/LineOfSightCondition.java`

## Types

### class `LineOfSightCondition`

```java
public class LineOfSightCondition extends SimpleCondition
```

#### Fields

- `BuilderCodec<LineOfSightCondition> CODEC`  
  _final_
- `return false`
- `NPCEntity> NPC_COMPONENT_TYPE`
- `PositionCache positionCache`
- `NPCEntity selfNpcComponent`
- `Ref<EntityStore> selfRef`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean evaluate(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nullable Ref<EntityStore> targetRef, @Nonnull CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **ctor** `getComponent(selfIndex, NPC_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getPositionCache()`
- **ctor** `getReferenceTo(selfIndex)`
- **method** `int getSimplicity()`  
  _public_

