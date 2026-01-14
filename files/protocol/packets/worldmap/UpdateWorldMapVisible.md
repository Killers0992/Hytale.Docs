# protocol/packets/worldmap/UpdateWorldMapVisible.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/worldmap/UpdateWorldMapVisible.java`

## Types

### class `UpdateWorldMapVisible`

```java
public class UpdateWorldMapVisible implements Packet /* */
```

#### Fields

- `UpdateWorldMapVisible copy`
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
- `UpdateWorldMapVisible obj`
- `return obj`
- `UpdateWorldMapVisible other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `boolean visible`  
  _public_

#### Methods / Constructors

- **method** `UpdateWorldMapVisible clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateWorldMapVisible deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UpdateWorldMapVisible)`
- **ctor** `return(this.visible == other.visible)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UpdateWorldMapVisible()`
- **method** `public UpdateWorldMapVisible(boolean visible)`
- **method** `public UpdateWorldMapVisible(@Nonnull UpdateWorldMapVisible other)`
- **method** `new UpdateWorldMapVisible()`
- **method** `new UpdateWorldMapVisible()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.visible ? 1 : 0)`

