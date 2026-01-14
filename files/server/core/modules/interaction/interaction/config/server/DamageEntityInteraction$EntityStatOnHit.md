# server/core/modules/interaction/interaction/config/server/DamageEntityInteraction$EntityStatOnHit.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/DamageEntityInteraction$EntityStatOnHit.java`

## Types

### class `EntityStatOnHit`

```java
public class EntityStatOnHit implements NetworkSerializable<EntityStatOnHit> /* */
```

#### Fields

- `float amount`  
  _protected_
- `BuilderCodec<EntityStatOnHit> CODEC`  
  _final_
- `float DEFAULT_MULTIPLIER_PER_EXTRA_ENTITY_HIT`  
  _final_
- `float[] DEFAULT_MULTIPLIERS_PER_ENTITIES_HIT`  
  _final_
- `String entityStatId`  
  _protected_
- `int entityStatIndex`  
  _private_
- `float multiplier`
- `float multiplierPerExtraEntityHit`  
  _protected_
- `float[] multipliersPerEntitiesHit`  
  _protected_

#### Methods / Constructors

- **ctor** `addStatValue(EntityStatMap.Predictable.SELF, this.entityStatIndex, multiplier * this.amount)`
- **ctor** `build()`
- **method** `new EntityStatOnHit(this.entityStatIndex, this.amount, this.multipliersPerEntitiesHit, this.multiplierPerExtraEntityHit)`
- **ctor** `getIndex(entityStatOnHitInteraction.entityStatId)`
- **ctor** `if(hits == 0)`
- **ctor** `if(hits <= this.multipliersPerEntitiesHit.length)`
- **method** `void processEntityStatsOnHit(int hits, @Nonnull EntityStatMap statMap)`  
  _public_
- **method** `EntityStatOnHit toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

