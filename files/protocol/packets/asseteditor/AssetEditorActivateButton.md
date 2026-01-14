# protocol/packets/asseteditor/AssetEditorActivateButton.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorActivateButton.java`

## Types

### class `AssetEditorActivateButton`

```java
public class AssetEditorActivateButton implements Packet
```

#### Fields

- `String buttonId`  
  _public_
- `int buttonIdLen`
- `int buttonIdLen`
- `int buttonIdVarLen`
- `AssetEditorActivateButton copy`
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
- `AssetEditorActivateButton obj`
- `return obj`
- `AssetEditorActivateButton other`
- `int PACKET_ID`  
  _final_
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

- **method** `public AssetEditorActivateButton()`
- **method** `public AssetEditorActivateButton(@Nullable String buttonId)`
- **method** `public AssetEditorActivateButton(@Nonnull AssetEditorActivateButton other)`
- **method** `new AssetEditorActivateButton()`
- **method** `new AssetEditorActivateButton()`
- **method** `AssetEditorActivateButton clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorActivateButton deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.buttonId, other.buttonId)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for ButtonId")`
- **ctor** `error("ButtonId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ButtonId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.buttonId })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(buttonIdLen < 0)`
- **ctor** `if(buttonIdLen > 4096000)`
- **ctor** `if(obj instanceof AssetEditorActivateButton)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ButtonId", buttonIdLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.buttonId)`
- **ctor** `stringTooLong("ButtonId", buttonIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.buttonId, 4096000)`

