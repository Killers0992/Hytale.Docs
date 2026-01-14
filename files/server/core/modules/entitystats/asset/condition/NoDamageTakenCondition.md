# server/core/modules/entitystats/asset/condition/NoDamageTakenCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/asset/condition/NoDamageTakenCondition.java`

## Types

### class `NoDamageTakenCondition`

```java
public class NoDamageTakenCondition extends Condition /* */
```

#### Fields

- `BuilderCodec<NoDamageTakenCondition> CODEC`  
  _final_
- `DamageDataComponent damageDataComponent`
- `Duration delay`  
  _protected_
- `Instant lastDamageTime`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean eval0(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime)`  
  _public_
- **ctor** `getLastDamageTime()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

