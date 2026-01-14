# server/npc/decisionmaker/core/conditions/IsInStateCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/IsInStateCondition.java`

## Types

### class `IsInStateCondition`

```java
public class IsInStateCondition extends SimpleCondition /* */
```

#### Fields

- `BuilderCodec<IsInStateCondition> CODEC`  
  _final_
- `NPCEntity npcComponent`
- `String state`  
  _protected_
- `StateSupport stateSupport`
- `String subState`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean evaluate(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **method** `String getState()`  
  _public_
- **ctor** `getStateSupport()`
- **ctor** `inState(this.state, this.subState)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

