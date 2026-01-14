# server/core/modules/entitystats/asset/condition/EntityStatBoundCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/asset/condition/EntityStatBoundCondition.java`

## Types

### class `EntityStatBoundCondition`

```java
abstract class EntityStatBoundCondition extends Condition /* */
```

#### Fields

- `BuilderCodec<EntityStatBoundCondition> CODEC`  
  _final_
- `EntityStatMap entityStatMapComponent`
- `return false`
- `return false`
- `int stat`  
  _protected_
- `EntityStatValue statValue`
- `String unknownStat`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public EntityStatBoundCondition(boolean inverse, int stat)`
- **method** `protected EntityStatBoundCondition()`
- **method** `boolean eval0(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime)`  
  _public_
- **method** `return eval0(ref, currentTime, statValue)`
- **method** `boolean eval0(@Nonnull Ref<EntityStore> paramRef, @Nonnull Instant paramInstant, @Nonnull EntityStatValue paramEntityStatValue)`  
  _abstract_
- **ctor** `get(this.stat)`
- **ctor** `getIndex(this.unknownStat)`
- **ctor** `if(this.stat == Integer.MIN_VALUE)`
- **ctor** `super(inverse)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

