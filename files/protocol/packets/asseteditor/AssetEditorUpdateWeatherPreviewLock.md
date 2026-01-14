# protocol/packets/asseteditor/AssetEditorUpdateWeatherPreviewLock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorUpdateWeatherPreviewLock.java`

## Types

### class `AssetEditorUpdateWeatherPreviewLock`

```java
public class AssetEditorUpdateWeatherPreviewLock implements Packet /* */
```

#### Fields

- `AssetEditorUpdateWeatherPreviewLock copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `boolean locked`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `AssetEditorUpdateWeatherPreviewLock obj`
- `return obj`
- `AssetEditorUpdateWeatherPreviewLock other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorUpdateWeatherPreviewLock()`
- **method** `public AssetEditorUpdateWeatherPreviewLock(boolean locked)`
- **method** `public AssetEditorUpdateWeatherPreviewLock(@Nonnull AssetEditorUpdateWeatherPreviewLock other)`
- **method** `new AssetEditorUpdateWeatherPreviewLock()`
- **method** `new AssetEditorUpdateWeatherPreviewLock()`
- **method** `AssetEditorUpdateWeatherPreviewLock clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorUpdateWeatherPreviewLock deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AssetEditorUpdateWeatherPreviewLock)`
- **ctor** `return(this.locked == other.locked)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.locked ? 1 : 0)`

