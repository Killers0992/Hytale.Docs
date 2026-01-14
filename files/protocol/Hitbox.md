# protocol/Hitbox.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Hitbox.java`

## Types

### class `Hitbox`

```java
public class Hitbox
```

#### Fields

- `Hitbox copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `float maxX`  
  _public_
- `float maxY`  
  _public_
- `float maxZ`  
  _public_
- `float minX`  
  _public_
- `float minY`  
  _public_
- `float minZ`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Hitbox obj`
- `return obj`
- `Hitbox other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Hitbox clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Hitbox deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 24 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **ctor** `getFloatLE(offset + 20)`
- **method** `int hashCode()`  
  _public_
- **method** `public Hitbox()`
- **method** `public Hitbox(float minX, float minY, float minZ, float maxX, float maxY, float maxZ)`
- **method** `public Hitbox(@Nonnull Hitbox other)`
- **method** `new Hitbox()`
- **method** `new Hitbox()`
- **ctor** `if(obj instanceof Hitbox)`
- **ctor** `return(this.minX == other.minX && this.minY == other.minY && this.minZ == other.minZ && this.maxX == other.maxX && this.maxY == other.maxY && this.maxZ == other.maxZ)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.minX)`
- **ctor** `writeFloatLE(this.minY)`
- **ctor** `writeFloatLE(this.minZ)`
- **ctor** `writeFloatLE(this.maxX)`
- **ctor** `writeFloatLE(this.maxY)`
- **ctor** `writeFloatLE(this.maxZ)`

