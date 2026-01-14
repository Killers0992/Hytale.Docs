# server/core/modules/entitystats/RegeneratingValue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/RegeneratingValue.java`

## Types

### class `RegeneratingValue`

```java
public class RegeneratingValue
```

#### Fields

- `return false`
- `EntityStatType.Regenerating regenerating`  
  _final_
- `float remainingUntilRegen`  
  _private_
- `float toAdd`

#### Methods / Constructors

- **ctor** `allConditionsMet(store, ref, currentTime, regenerating)`
- **ctor** `clampAmount(toAdd, currentAmount, value)`
- **ctor** `getInterval()`
- **ctor** `getModifier(store, ref, currentTime)`
- **method** `EntityStatType.Regenerating getRegenerating()`  
  _public_
- **ctor** `if(this.remainingUntilRegen < 0.0F)`
- **method** `new MatchException(null, null)`
- **method** `float regenerate(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime, float dt, @Nonnull EntityStatValue value, float currentAmount)`  
  _public_
- **method** `public RegeneratingValue(@Nonnull EntityStatType.Regenerating regenerating)`
- **method** `boolean shouldRegenerate(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime, float dt, @Nonnull EntityStatType.Regenerating regenerating)`  
  _public_
- **method** `String toString()`  
  _public_

