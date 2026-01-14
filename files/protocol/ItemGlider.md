# protocol/ItemGlider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemGlider.java`

## Types

### class `ItemGlider`

```java
public class ItemGlider
```

#### Fields

- `ItemGlider copy`
- `return copy`
- `float fallSpeedMultiplier`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float horizontalSpeedMultiplier`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ItemGlider obj`
- `return obj`
- `ItemGlider other`
- `float speed`  
  _public_
- `float terminalVelocity`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ItemGlider clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ItemGlider deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 16 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ItemGlider)`
- **method** `public ItemGlider()`
- **method** `public ItemGlider(float terminalVelocity, float fallSpeedMultiplier, float horizontalSpeedMultiplier, float speed)`
- **method** `public ItemGlider(@Nonnull ItemGlider other)`
- **method** `new ItemGlider()`
- **method** `new ItemGlider()`
- **ctor** `return(this.terminalVelocity == other.terminalVelocity && this.fallSpeedMultiplier == other.fallSpeedMultiplier && this.horizontalSpeedMultiplier == other.horizontalSpeedMultiplier && this.speed == other.speed)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.terminalVelocity)`
- **ctor** `writeFloatLE(this.fallSpeedMultiplier)`
- **ctor** `writeFloatLE(this.horizontalSpeedMultiplier)`
- **ctor** `writeFloatLE(this.speed)`

