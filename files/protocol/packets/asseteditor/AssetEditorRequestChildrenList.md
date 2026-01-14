# protocol/packets/asseteditor/AssetEditorRequestChildrenList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorRequestChildrenList.java`

## Types

### class `AssetEditorRequestChildrenList`

```java
public class AssetEditorRequestChildrenList implements Packet /* */
```

#### Fields

- `AssetEditorRequestChildrenList copy`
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
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AssetEditorRequestChildrenList obj`
- `return obj`
- `AssetEditorRequestChildrenList other`
- `int PACKET_ID`  
  _final_
- `AssetPath path`  
  _public_
- `ValidationResult pathResult`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorRequestChildrenList()`
- **method** `public AssetEditorRequestChildrenList(@Nullable AssetPath path)`
- **method** `public AssetEditorRequestChildrenList(@Nonnull AssetEditorRequestChildrenList other)`
- **method** `new AssetEditorRequestChildrenList()`
- **method** `new AssetEditorRequestChildrenList()`
- **method** `AssetEditorRequestChildrenList clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorRequestChildrenList deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.path, other.path)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.path })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AssetEditorRequestChildrenList)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`

