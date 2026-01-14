# protocol/packets/interface_/PortalDef.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/PortalDef.java`

## Types

### class `PortalDef`

```java
public class PortalDef
```

#### Fields

- `int breachSeconds`  
  _public_
- `PortalDef copy`
- `return copy`
- `int explorationSeconds`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `String nameKey`  
  _public_
- `int nameKeyLen`
- `int nameKeyLen`
- `int nameKeyVarLen`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `PortalDef obj`
- `return obj`
- `PortalDef other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `PortalDef clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `PortalDef deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid string length for NameKey")`
- **ctor** `error("NameKey exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading NameKey")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(nameKeyLen < 0)`
- **ctor** `if(nameKeyLen > 4096000)`
- **ctor** `if(obj instanceof PortalDef)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("NameKey", nameKeyLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `public PortalDef()`
- **method** `public PortalDef(@Nullable String nameKey, int explorationSeconds, int breachSeconds)`
- **method** `public PortalDef(@Nonnull PortalDef other)`
- **method** `new PortalDef()`
- **method** `new PortalDef()`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.nameKey)`
- **ctor** `stringTooLong("NameKey", nameKeyLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.explorationSeconds)`
- **ctor** `writeIntLE(this.breachSeconds)`
- **ctor** `writeVarString(buf, this.nameKey, 4096000)`

