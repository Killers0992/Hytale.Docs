# server/core/modules/entitystats/asset/condition/Condition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/asset/condition/Condition.java`

## Types

### class `Condition`

```java
abstract class Condition
```

#### Fields

- `boolean allMet`
- `return allMet`
- `BuilderCodec<Condition> BASE_CODEC`  
  _final_
- `CodecMapCodec<Condition> CODEC`  
  _final_
- `boolean inverse`  
  _protected_
- `return true`

#### Methods / Constructors

- **method** `boolean allConditionsMet(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime, @Nonnull EntityStatType.Regenerating regenerating)`  
  _static_
- **method** `boolean allConditionsMet(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime, @Nonnull Condition[] conditions)`  
  _static_
- **ctor** `build()`
- **method** `new CodecMapCodec()`
- **method** `protected Condition()`
- **method** `public Condition(boolean inverse)`
- **method** `boolean eval(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime)`  
  _public_
- **method** `boolean eval0(@Nonnull ComponentAccessor<EntityStore> paramComponentAccessor, @Nonnull Ref<EntityStore> paramRef, @Nonnull Instant paramInstant)`  
  _abstract_
- **ctor** `for(Condition condition : conditions)`
- **method** `String toString()`  
  _public_

