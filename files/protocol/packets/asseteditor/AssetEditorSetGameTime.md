# protocol/packets/asseteditor/AssetEditorSetGameTime.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorSetGameTime.java`

## Types

### class `AssetEditorSetGameTime`

```java
public class AssetEditorSetGameTime implements Packet
```

#### Fields

- `AssetEditorSetGameTime copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `InstantData gameTime`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `AssetEditorSetGameTime obj`
- `return obj`
- `AssetEditorSetGameTime other`
- `int PACKET_ID`  
  _final_
- `boolean paused`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorSetGameTime()`
- **method** `public AssetEditorSetGameTime(@Nullable InstantData gameTime, boolean paused)`
- **method** `public AssetEditorSetGameTime(@Nonnull AssetEditorSetGameTime other)`
- **method** `new AssetEditorSetGameTime()`
- **method** `new AssetEditorSetGameTime()`
- **method** `AssetEditorSetGameTime clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorSetGameTime deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 14 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.gameTime != null)`
- **ctor** `if(obj instanceof AssetEditorSetGameTime)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.paused ? 1 : 0)`
- **ctor** `writeZero(12)`

