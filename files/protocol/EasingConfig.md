# protocol/EasingConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EasingConfig.java`

## Types

### class `EasingConfig`

```java
public class EasingConfig
```

#### Fields

- `EasingConfig copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `EasingConfig obj`
- `return obj`
- `EasingConfig other`
- `float time`  
  _public_
- `return true`
- `EasingType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `EasingConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `EasingConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public EasingConfig(float time, @Nonnull EasingType type)`
- **method** `public EasingConfig(@Nonnull EasingConfig other)`
- **method** `new EasingConfig()`
- **method** `new EasingConfig()`
- **method** `public EasingConfig()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof EasingConfig)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.time)`

