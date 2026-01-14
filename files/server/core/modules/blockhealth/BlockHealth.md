# server/core/modules/blockhealth/BlockHealth.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/blockhealth/BlockHealth.java`

## Types

### class `BlockHealth`

```java
public class BlockHealth implements Cloneable
```

#### Fields

- `float health`  
  _private_
- `Instant lastDamageGameTime`  
  _private_
- `BlockHealth NO_DAMAGE_INSTANCE`  
  _final_

#### Methods / Constructors

- **method** `public BlockHealth()`
- **method** `public BlockHealth(float health, Instant lastDamageGameTime)`
- **method** `new BlockHealth(this.health, this.lastDamageGameTime)`
- **method** `BlockHealth clone()`  
  _protected_
- **method** `void deserialize(@Nonnull ByteBuf buf, byte version)`  
  _public_
- **method** `float getHealth()`  
  _public_
- **method** `Instant getLastDamageGameTime()`  
  _public_
- **method** `boolean isDestroyed()`  
  _public_
- **method** `boolean isFullHealth()`  
  _public_
- **ctor** `readFloat()`
- **ctor** `return(this.health >= 1.0D)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `void setHealth(float health)`  
  _public_
- **method** `void setHealth(float health)`  
  _public_
- **method** `void setLastDamageGameTime(Instant lastDamageGameTime)`  
  _public_
- **method** `void setLastDamageGameTime(Instant lastDamageGameTime)`  
  _public_
- **ctor** `this(1.0F, Instant.MIN)`
- **method** `String toString()`  
  _public_
- **method** `new UnsupportedOperationException("NO_DAMAGE_INSTANCE is immutable!")`
- **method** `new UnsupportedOperationException("NO_DAMAGE_INSTANCE is immutable!")`
- **ctor** `writeFloat(this.health)`

