# protocol/packets/asseteditor/AssetEditorPreviewCameraSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorPreviewCameraSettings.java`

## Types

### class `AssetEditorPreviewCameraSettings`

```java
public class AssetEditorPreviewCameraSettings
```

#### Fields

- `Vector3f cameraOrientation`  
  _public_
- `Vector3f cameraPosition`  
  _public_
- `AssetEditorPreviewCameraSettings copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `float modelScale`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `AssetEditorPreviewCameraSettings obj`
- `return obj`
- `AssetEditorPreviewCameraSettings other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorPreviewCameraSettings()`
- **method** `public AssetEditorPreviewCameraSettings(float modelScale, @Nullable Vector3f cameraPosition, @Nullable Vector3f cameraOrientation)`
- **method** `public AssetEditorPreviewCameraSettings(@Nonnull AssetEditorPreviewCameraSettings other)`
- **method** `new AssetEditorPreviewCameraSettings()`
- **method** `new AssetEditorPreviewCameraSettings()`
- **method** `AssetEditorPreviewCameraSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorPreviewCameraSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 17)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 29 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.cameraPosition != null)`
- **ctor** `if(this.cameraOrientation != null)`
- **ctor** `if(obj instanceof AssetEditorPreviewCameraSettings)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.modelScale)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

