# protocol/Asset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Asset.java`

## Types

### class `Asset`

```java
public class Asset
```

#### Fields

- `Asset copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String hash`  
  _public_
- `int MAX_SIZE`  
  _final_
- `String name`  
  _public_
- `int nameLen`
- `int nameLen`
- `int nameVarLen`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Asset obj`
- `return obj`
- `Asset other`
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

- **method** `public Asset(@Nonnull String hash, @Nonnull String name)`
- **method** `public Asset(@Nonnull Asset other)`
- **method** `new Asset()`
- **method** `new Asset()`
- **method** `public Asset()`
- **method** `Asset clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Asset deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 64 bytes")`
- **ctor** `error("Invalid string length for Name")`
- **ctor** `error("Name exceeds max length 512")`
- **ctor** `error("Buffer overflow reading Name")`
- **ctor** `hash(new Object[] { this.hash, this.name })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 512)`
- **ctor** `if(obj instanceof Asset)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readFixedAsciiString(buf, offset + 0, 64)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.name)`
- **ctor** `stringTooLong("Name", nameLen, 512)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFixedAsciiString(buf, this.hash, 64)`
- **ctor** `writeVarString(buf, this.name, 512)`

