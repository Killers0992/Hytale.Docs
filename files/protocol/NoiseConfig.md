# protocol/NoiseConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/NoiseConfig.java`

## Types

### class `NoiseConfig`

```java
public class NoiseConfig
```

#### Fields

- `float amplitude`  
  _public_
- `ClampConfig clamp`  
  _public_
- `NoiseConfig copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float frequency`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `NoiseConfig obj`
- `return obj`
- `NoiseConfig other`
- `int seed`  
  _public_
- `return true`
- `NoiseType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `NoiseConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `NoiseConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 14)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 23 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 6)`
- **ctor** `getFloatLE(offset + 10)`
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.clamp != null)`
- **ctor** `if(obj instanceof NoiseConfig)`
- **method** `public NoiseConfig(int seed, @Nonnull NoiseType type, float frequency, float amplitude, @Nullable ClampConfig clamp)`
- **method** `public NoiseConfig(@Nonnull NoiseConfig other)`
- **method** `new NoiseConfig()`
- **method** `new NoiseConfig()`
- **method** `public NoiseConfig()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.frequency)`
- **ctor** `writeFloatLE(this.amplitude)`
- **ctor** `writeIntLE(this.seed)`
- **ctor** `writeZero(9)`

