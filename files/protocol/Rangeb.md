# protocol/Rangeb.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Rangeb.java`

## Types

### class `Rangeb`

```java
public class Rangeb
```

#### Fields

- `Rangeb copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `byte max`  
  _public_
- `int MAX_SIZE`  
  _final_
- `byte min`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Rangeb obj`
- `return obj`
- `Rangeb other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Rangeb clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Rangeb deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `getByte(offset + 0)`
- **ctor** `getByte(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Rangeb)`
- **method** `public Rangeb()`
- **method** `public Rangeb(byte min, byte max)`
- **method** `public Rangeb(@Nonnull Rangeb other)`
- **method** `new Rangeb()`
- **method** `new Rangeb()`
- **ctor** `return(this.min == other.min && this.max == other.max)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.min)`
- **ctor** `writeByte(this.max)`

