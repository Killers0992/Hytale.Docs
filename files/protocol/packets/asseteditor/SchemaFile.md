# protocol/packets/asseteditor/SchemaFile.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/SchemaFile.java`

## Types

### class `SchemaFile`

```java
public class SchemaFile
```

#### Fields

- `String content`  
  _public_
- `int contentLen`
- `int contentLen`
- `int contentVarLen`
- `SchemaFile copy`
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
- `byte nullBits`
- `byte nullBits`
- `SchemaFile obj`
- `return obj`
- `SchemaFile other`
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

- **method** `SchemaFile clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SchemaFile deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.content, other.content)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for Content")`
- **ctor** `error("Content exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Content")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.content })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(contentLen < 0)`
- **ctor** `if(contentLen > 4096000)`
- **ctor** `if(obj instanceof SchemaFile)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Content", contentLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `public SchemaFile()`
- **method** `public SchemaFile(@Nullable String content)`
- **method** `public SchemaFile(@Nonnull SchemaFile other)`
- **method** `new SchemaFile()`
- **method** `new SchemaFile()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.content)`
- **ctor** `stringTooLong("Content", contentLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.content, 4096000)`

