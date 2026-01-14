# protocol/Edge.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Edge.java`

## Types

### class `Edge`

```java
public class Edge
```

#### Fields

- `ColorAlpha color`  
  _public_
- `Edge copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `Edge obj`
- `return obj`
- `Edge other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float width`  
  _public_

#### Methods / Constructors

- **method** `Edge clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Edge deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `public Edge()`
- **method** `public Edge(@Nullable ColorAlpha color, float width)`
- **method** `public Edge(@Nonnull Edge other)`
- **method** `new Edge()`
- **method** `new Edge()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.color != null)`
- **ctor** `if(obj instanceof Edge)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.width)`
- **ctor** `writeZero(4)`

