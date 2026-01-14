# server/npc/decisionmaker/core/conditions/NearbyCountCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/NearbyCountCondition.java`

## Types

### class `NearbyCountCondition`

```java
public class NearbyCountCondition extends ScaledCurveCondition /* */
```

#### Fields

- `BuilderCodec<NearbyCountCondition> CODEC`  
  _final_
- `boolean includePlayers`  
  _protected_
- `String npcGroup`  
  _protected_
- `int npcGroupIndex`  
  _protected_
- `PositionCache positionCache`
- `PositionCache positionCache`
- `double range`  
  _protected_
- `NPCEntity selfNpcComponent`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean filterNPC(@Nonnull Role role, Ref<EntityStore> ref, @Nonnull NearbyCountCondition _this, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `double getInput(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _protected_
- **method** `String getNpcGroup()`  
  _public_
- **method** `int getNpcGroupIndex()`  
  _public_
- **ctor** `getPositionCache()`
- **ctor** `getPositionCache()`
- **method** `double getRange()`  
  _public_
- **ctor** `requireEntityDistanceSorted(this.range)`
- **ctor** `requirePlayerDistanceSorted(this.range)`
- **method** `void setupNPC(@Nonnull Role role)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

