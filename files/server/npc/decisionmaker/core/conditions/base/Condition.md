# server/npc/decisionmaker/core/conditions/base/Condition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/conditions/base/Condition.java`

## Types

### class `Condition`

```java
abstract class Condition implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, Condition>> /* */
```

#### Fields

- `int ALWAYS_TRUE_SIMPLICITY`  
  _final_
- `Condition>> ASSET_STORE`
- `return ASSET_STORE`
- `BuilderCodec<Condition> BASE_CODEC`  
  _final_
- `int BOOLEAN_CHECK_SIMPLICITY`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `Condition> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `int HIGH_COST_SIMPLICITY`  
  _final_
- `String id`  
  _protected_
- `double NO_TARGET`  
  _final_
- `int NORMALISED_CURVE_SIMPLICITY`  
  _final_
- `WeakReference<Condition> reference`  
  _protected_
- `int SCALED_CURVE_SIMPLICITY`  
  _final_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **method** `new AlwaysTrueCondition(id)`
- **method** `private AlwaysTrueCondition(String id)`
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `double calculateUtility(int paramInt, ArchetypeChunk<EntityStore> paramArchetypeChunk, Ref<EntityStore> paramRef, CommandBuffer<EntityStore> paramCommandBuffer, EvaluationContext paramEvaluationContext)`  
  _abstract_
- **method** `double calculateUtility(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _public_
- **method** `public Condition(String id)`
- **method** `protected Condition()`
- **method** `Condition getAlwaysTrueFor(String id)`  
  _static_
- **method** `Condition> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `Condition>> getAssetStore()`
- **ctor** `getAssetStore(Condition.class)`
- **method** `String getId()`  
  _public_
- **method** `WeakReference<Condition> getReference()`  
  _public_
- **method** `int getSimplicity()`  
  _abstract_
- **method** `int getSimplicity()`  
  _public_
- **ctor** `register("OwnStatPercent", SelfStatPercentageCondition.class, SelfStatPercentageCondition.CODEC)`
- **ctor** `register("TargetStatPercent", TargetStatPercentageCondition.class, TargetStatPercentageCondition.CODEC)`
- **ctor** `register("OwnStatAbsolute", SelfStatAbsoluteCondition.class, SelfStatAbsoluteCondition.CODEC)`
- **ctor** `register("TargetStatAbsolute", TargetStatAbsoluteCondition.class, TargetStatAbsoluteCondition.CODEC)`
- **ctor** `register("HasTarget", HasTargetCondition.class, HasTargetCondition.CODEC)`
- **ctor** `register("TimeOfDay", TimeOfDayCondition.class, TimeOfDayCondition.CODEC)`
- **ctor** `register("IsInState", IsInStateCondition.class, IsInStateCondition.CODEC)`
- **ctor** `register("NearbyCount", NearbyCountCondition.class, NearbyCountCondition.CODEC)`
- **ctor** `register("TimeSinceLastUsed", TimeSinceLastUsedCondition.class, TimeSinceLastUsedCondition.CODEC)`
- **ctor** `register("TargetDistance", TargetDistanceCondition.class, TargetDistanceCondition.CODEC)`
- **ctor** `register("Randomiser", RandomiserCondition.class, RandomiserCondition.CODEC)`
- **ctor** `register("LineOfSight", LineOfSightCondition.class, LineOfSightCondition.CODEC)`
- **ctor** `register("TargetMovementState", TargetMovementStateCondition.class, TargetMovementStateCondition.CODEC)`
- **method** `void setupNPC(Role role)`  
  _public_
- **method** `void setupNPC(Holder<EntityStore> holder)`  
  _public_
- **ctor** `super(id)`
- **method** `String toString()`  
  _public_

### class `AlwaysTrueCondition`

```java
static class AlwaysTrueCondition extends Condition
```

#### Methods / Constructors

- **method** `private AlwaysTrueCondition(String id)`
- **method** `double calculateUtility(int selfIndex, ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, EvaluationContext context)`  
  _public_
- **method** `int getSimplicity()`  
  _public_
- **ctor** `super(id)`

