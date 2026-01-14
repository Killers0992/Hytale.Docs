# protocol/packets/asseteditor/AssetEditorUpdateSecondsPerGameDay.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorUpdateSecondsPerGameDay.java`

## Types

### class `AssetEditorUpdateSecondsPerGameDay`

```java
public class AssetEditorUpdateSecondsPerGameDay implements Packet /* */
```

#### Fields

- `AssetEditorUpdateSecondsPerGameDay copy`
- `return copy`
- `int daytimeDurationSeconds`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int nighttimeDurationSeconds`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `AssetEditorUpdateSecondsPerGameDay obj`
- `return obj`
- `AssetEditorUpdateSecondsPerGameDay other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorUpdateSecondsPerGameDay()`
- **method** `public AssetEditorUpdateSecondsPerGameDay(int daytimeDurationSeconds, int nighttimeDurationSeconds)`
- **method** `public AssetEditorUpdateSecondsPerGameDay(@Nonnull AssetEditorUpdateSecondsPerGameDay other)`
- **method** `new AssetEditorUpdateSecondsPerGameDay()`
- **method** `new AssetEditorUpdateSecondsPerGameDay()`
- **method** `AssetEditorUpdateSecondsPerGameDay clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorUpdateSecondsPerGameDay deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AssetEditorUpdateSecondsPerGameDay)`
- **ctor** `return(this.daytimeDurationSeconds == other.daytimeDurationSeconds && this.nighttimeDurationSeconds == other.nighttimeDurationSeconds)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.daytimeDurationSeconds)`
- **ctor** `writeIntLE(this.nighttimeDurationSeconds)`

