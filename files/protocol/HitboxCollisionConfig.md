# protocol/HitboxCollisionConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/HitboxCollisionConfig.java`

## Types

### class `HitboxCollisionConfig`

```java
public class HitboxCollisionConfig
```

#### Fields

- `CollisionType collisionType`  
  _public_
- `HitboxCollisionConfig copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `HitboxCollisionConfig obj`
- `return obj`
- `HitboxCollisionConfig other`
- `float softCollisionOffsetRatio`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `HitboxCollisionConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `HitboxCollisionConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **method** `public HitboxCollisionConfig(@Nonnull CollisionType collisionType, float softCollisionOffsetRatio)`
- **method** `public HitboxCollisionConfig(@Nonnull HitboxCollisionConfig other)`
- **method** `new HitboxCollisionConfig()`
- **method** `new HitboxCollisionConfig()`
- **method** `public HitboxCollisionConfig()`
- **ctor** `if(obj instanceof HitboxCollisionConfig)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.softCollisionOffsetRatio)`

