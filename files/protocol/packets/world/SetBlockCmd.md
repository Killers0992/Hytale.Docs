# protocol/packets/world/SetBlockCmd.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SetBlockCmd.java`

## Types

### class `SetBlockCmd`

```java
public class SetBlockCmd
```

#### Fields

- `int blockId`  
  _public_
- `SetBlockCmd copy`
- `return copy`
- `return false`
- `short filler`  
  _public_
- `int FIXED_BLOCK_SIZE`  
  _final_
- `short index`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SetBlockCmd obj`
- `return obj`
- `SetBlockCmd other`
- `byte rotation`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetBlockCmd clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetBlockCmd deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `getByte(offset + 8)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getShortLE(offset + 0)`
- **ctor** `getShortLE(offset + 6)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetBlockCmd)`
- **ctor** `return(this.index == other.index && this.blockId == other.blockId && this.filler == other.filler && this.rotation == other.rotation)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetBlockCmd()`
- **method** `public SetBlockCmd(short index, int blockId, short filler, byte rotation)`
- **method** `public SetBlockCmd(@Nonnull SetBlockCmd other)`
- **method** `new SetBlockCmd()`
- **method** `new SetBlockCmd()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.rotation)`
- **ctor** `writeIntLE(this.blockId)`
- **ctor** `writeShortLE(this.index)`
- **ctor** `writeShortLE(this.filler)`

