# protocol/RailConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RailConfig.java`

## Types

### class `RailConfig`

```java
public class RailConfig
```

#### Fields

- `int arrLen`
- `< arrLen`
- `RailConfig copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `RailConfig obj`
- `return obj`
- `RailConfig other`
- `RailPoint[] points`  
  _public_
- `int pointsCount`
- `< pointsCount`
- `int pointsCount`
- `int pointsVarLen`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Points", pointsCount, 4096000)`
- **ctor** `arrayTooLong("Points", this.points.length, 4096000)`
- **method** `RailConfig clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeSize()`  
  _public_
- **method** `RailConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Points")`
- **ctor** `error("Points exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Points")`
- **ctor** `for(int i = 0; i < pointsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.points != null)`
- **ctor** `if(pointsCount < 0)`
- **ctor** `if(pointsCount > 4096000)`
- **ctor** `if(obj instanceof RailConfig)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Points", pointsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `public RailConfig()`
- **method** `public RailConfig(@Nullable RailPoint[] points)`
- **method** `public RailConfig(@Nonnull RailConfig other)`
- **method** `new RailConfig()`
- **method** `new RailConfig()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(pointsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.points.length)`
- **ctor** `writeByte(nullBits)`

