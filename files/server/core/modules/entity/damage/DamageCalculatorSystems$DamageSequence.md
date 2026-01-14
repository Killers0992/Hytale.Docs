# server/core/modules/entity/damage/DamageCalculatorSystems$DamageSequence.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DamageCalculatorSystems$DamageSequence.java`

## Types

### class `DamageSequence`

```java
public class DamageSequence
```

#### Fields

- `DamageCalculator damageCalculator`  
  _final_
- `DamageEntityInteraction.EntityStatOnHit[] entityStatOnHit`  
  _private_
- `DamageCalculatorSystems.Sequence sequence`  
  _final_

#### Methods / Constructors

- **method** `void addSequentialHit()`  
  _public_
- **method** `public DamageSequence(@Nonnull DamageCalculatorSystems.Sequence sequence, @Nonnull DamageCalculator damageCalculator)`
- **method** `DamageCalculator getDamageCalculator()`  
  _public_
- **method** `DamageEntityInteraction.EntityStatOnHit[] getEntityStatOnHit()`  
  _public_
- **method** `int getSequentialHits()`  
  _public_
- **method** `void setEntityStatOnHit(@Nullable DamageEntityInteraction.EntityStatOnHit[] entityStatOnHit)`  
  _public_

