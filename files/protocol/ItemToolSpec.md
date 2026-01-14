# protocol/ItemToolSpec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemToolSpec.java`

## Types

### class `ItemToolSpec`

```java
public class ItemToolSpec
```

#### Fields

- `ItemToolSpec copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String gatherType`  
  _public_
- `int gatherTypeLen`
- `int gatherTypeLen`
- `int gatherTypeVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ItemToolSpec obj`
- `return obj`
- `ItemToolSpec other`
- `int pos`
- `int pos`
- `int pos`
- `float power`  
  _public_
- `int quality`  
  _public_
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ItemToolSpec clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ItemToolSpec deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid string length for GatherType")`
- **ctor** `error("GatherType exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading GatherType")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(gatherTypeLen < 0)`
- **ctor** `if(gatherTypeLen > 4096000)`
- **ctor** `if(obj instanceof ItemToolSpec)`
- **method** `public ItemToolSpec()`
- **method** `public ItemToolSpec(@Nullable String gatherType, float power, int quality)`
- **method** `public ItemToolSpec(@Nonnull ItemToolSpec other)`
- **method** `new ItemToolSpec()`
- **method** `new ItemToolSpec()`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("GatherType", gatherTypeLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.gatherType)`
- **ctor** `stringTooLong("GatherType", gatherTypeLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.power)`
- **ctor** `writeIntLE(this.quality)`
- **ctor** `writeVarString(buf, this.gatherType, 4096000)`

