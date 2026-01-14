# protocol/packets/asseteditor/AuthorInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AuthorInfo.java`

## Types

### class `AuthorInfo`

```java
public class AuthorInfo
```

#### Fields

- `AuthorInfo copy`
- `return copy`
- `String email`  
  _public_
- `int emailLen`
- `int emailLen`
- `int emailOffset`
- `int emailOffsetSlot`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `String name`  
  _public_
- `int nameLen`
- `int nameLen`
- `int nameOffset`
- `int nameOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AuthorInfo obj`
- `return obj`
- `AuthorInfo other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `String url`  
  _public_
- `int urlLen`
- `int urlLen`
- `int urlOffset`
- `int urlOffsetSlot`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **method** `public AuthorInfo()`
- **method** `public AuthorInfo(@Nullable String name, @Nullable String email, @Nullable String url)`
- **method** `public AuthorInfo(@Nonnull AuthorInfo other)`
- **method** `new AuthorInfo()`
- **method** `new AuthorInfo()`
- **method** `AuthorInfo clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AuthorInfo deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Name")`
- **ctor** `error("Offset out of bounds for Name")`
- **ctor** `error("Invalid string length for Name")`
- **ctor** `error("Name exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Name")`
- **ctor** `error("Invalid offset for Email")`
- **ctor** `error("Offset out of bounds for Email")`
- **ctor** `error("Invalid string length for Email")`
- **ctor** `error("Email exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Email")`
- **ctor** `error("Invalid offset for Url")`
- **ctor** `error("Offset out of bounds for Url")`
- **ctor** `error("Invalid string length for Url")`
- **ctor** `error("Url exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Url")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `hash(new Object[] { this.name, this.email, this.url })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.name != null)`
- **ctor** `if(this.email != null)`
- **ctor** `if(this.url != null)`
- **ctor** `if(nameOffset < 0)`
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 4096000)`
- **ctor** `if(emailOffset < 0)`
- **ctor** `if(emailLen < 0)`
- **ctor** `if(emailLen > 4096000)`
- **ctor** `if(urlOffset < 0)`
- **ctor** `if(urlLen < 0)`
- **ctor** `if(urlLen > 4096000)`
- **ctor** `if(obj instanceof AuthorInfo)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `negativeLength("Email", emailLen)`
- **ctor** `negativeLength("Url", urlLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(nameOffsetSlot, -1)`
- **ctor** `setIntLE(emailOffsetSlot, -1)`
- **ctor** `setIntLE(urlOffsetSlot, -1)`
- **ctor** `stringSize(this.name)`
- **ctor** `stringSize(this.email)`
- **ctor** `stringSize(this.url)`
- **ctor** `stringTooLong("Name", nameLen, 4096000)`
- **ctor** `stringTooLong("Email", emailLen, 4096000)`
- **ctor** `stringTooLong("Url", urlLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.name, 4096000)`
- **ctor** `writeVarString(buf, this.email, 4096000)`
- **ctor** `writeVarString(buf, this.url, 4096000)`

