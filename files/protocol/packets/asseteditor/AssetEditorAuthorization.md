# protocol/packets/asseteditor/AssetEditorAuthorization.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorAuthorization.java`

## Types

### class `AssetEditorAuthorization`

```java
public class AssetEditorAuthorization implements Packet /* */
```

#### Fields

- `boolean canUse`  
  _public_
- `AssetEditorAuthorization copy`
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
- `AssetEditorAuthorization obj`
- `return obj`
- `AssetEditorAuthorization other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorAuthorization()`
- **method** `public AssetEditorAuthorization(boolean canUse)`
- **method** `public AssetEditorAuthorization(@Nonnull AssetEditorAuthorization other)`
- **method** `new AssetEditorAuthorization()`
- **method** `new AssetEditorAuthorization()`
- **method** `AssetEditorAuthorization clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorAuthorization deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AssetEditorAuthorization)`
- **ctor** `return(this.canUse == other.canUse)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.canUse ? 1 : 0)`

