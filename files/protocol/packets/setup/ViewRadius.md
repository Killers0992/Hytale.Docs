# protocol/packets/setup/ViewRadius.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/setup/ViewRadius.java`

## Types

### class `ViewRadius`

```java
public class ViewRadius implements Packet /* */
```

#### Fields

- `ViewRadius copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ViewRadius obj`
- `return obj`
- `ViewRadius other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int value`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ViewRadius clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ViewRadius deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ViewRadius)`
- **ctor** `return(this.value == other.value)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public ViewRadius()`
- **method** `public ViewRadius(int value)`
- **method** `public ViewRadius(@Nonnull ViewRadius other)`
- **method** `new ViewRadius()`
- **method** `new ViewRadius()`
- **ctor** `writeIntLE(this.value)`

