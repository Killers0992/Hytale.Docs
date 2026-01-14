# protocol/packets/interface_/UpdateLanguage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/UpdateLanguage.java`

## Types

### class `UpdateLanguage`

```java
public class UpdateLanguage implements Packet
```

#### Fields

- `UpdateLanguage copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `String language`  
  _public_
- `int languageLen`
- `int languageLen`
- `int languageVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateLanguage obj`
- `return obj`
- `UpdateLanguage other`
- `int PACKET_ID`  
  _final_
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

- **method** `UpdateLanguage clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateLanguage deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.language, other.language)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for Language")`
- **ctor** `error("Language exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Language")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.language })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(languageLen < 0)`
- **ctor** `if(languageLen > 4096000)`
- **ctor** `if(obj instanceof UpdateLanguage)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Language", languageLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.language)`
- **ctor** `stringTooLong("Language", languageLen, 4096000)`
- **method** `public UpdateLanguage()`
- **method** `public UpdateLanguage(@Nullable String language)`
- **method** `public UpdateLanguage(@Nonnull UpdateLanguage other)`
- **method** `new UpdateLanguage()`
- **method** `new UpdateLanguage()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.language, 4096000)`

