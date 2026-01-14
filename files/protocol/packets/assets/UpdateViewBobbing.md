# protocol/packets/assets/UpdateViewBobbing.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateViewBobbing.java`

## Types

### class `UpdateViewBobbing`

```java
public class UpdateViewBobbing implements Packet
```

#### Fields

- `UpdateViewBobbing copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `MovementType key`
- `ViewBobbing> m`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateViewBobbing obj`
- `return obj`
- `UpdateViewBobbing other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `ViewBobbing> profiles`
- `int profilesCount`
- `< profilesCount`
- `int profilesCount`
- `< profilesCount`
- `int profilesSize`
- `int size`
- `return size`
- `return true`
- `UpdateType type`  
  _public_
- `ViewBobbing val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateViewBobbing clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateViewBobbing deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Profiles", profilesCount, 4096000)`
- **ctor** `duplicateKey("profiles", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid dictionary count for Profiles")`
- **ctor** `error("Profiles exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < profilesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < profilesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.type, this.profiles })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.profiles != null)`
- **ctor** `if(this.profiles != null)`
- **ctor** `if(profilesCount < 0)`
- **ctor** `if(profilesCount > 4096000)`
- **ctor** `if(this.profiles != null)`
- **ctor** `if(obj instanceof UpdateViewBobbing)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Profiles", profilesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(profilesCount)`
- **method** `public UpdateViewBobbing(@Nonnull UpdateType type, @Nullable Map<MovementType, ViewBobbing> profiles)`
- **method** `public UpdateViewBobbing(@Nonnull UpdateViewBobbing other)`
- **method** `new UpdateViewBobbing()`
- **method** `new UpdateViewBobbing()`
- **method** `public UpdateViewBobbing()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

