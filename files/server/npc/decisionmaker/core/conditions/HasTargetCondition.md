# server/npc/decisionmaker/core/conditions/HasTargetCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/HasTargetCondition.java`

## Types

### class `HasTargetCondition`

```java
public class HasTargetCondition extends SimpleCondition /* */
```

#### Fields

- `BuilderCodec<HasTargetCondition> CODEC`  
  _final_
- `NPCEntity npcComponent`
- `String targetSlot`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean evaluate(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **method** `String getTargetSlot()`  
  _public_
- **ctor** `hasMarkedEntityInSlot(this.targetSlot)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

