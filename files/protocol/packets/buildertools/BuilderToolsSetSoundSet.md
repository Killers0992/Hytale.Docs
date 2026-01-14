# protocol/packets/buildertools/BuilderToolsSetSoundSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolsSetSoundSet.java`

## Types

### class `BuilderToolsSetSoundSet`

```java
public class BuilderToolsSetSoundSet implements Packet /* */
```

#### Fields

- `BuilderToolsSetSoundSet copy`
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
- `BuilderToolsSetSoundSet obj`
- `return obj`
- `BuilderToolsSetSoundSet other`
- `int PACKET_ID`  
  _final_
- `int soundSetIndex`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolsSetSoundSet()`
- **method** `public BuilderToolsSetSoundSet(int soundSetIndex)`
- **method** `public BuilderToolsSetSoundSet(@Nonnull BuilderToolsSetSoundSet other)`
- **method** `new BuilderToolsSetSoundSet()`
- **method** `new BuilderToolsSetSoundSet()`
- **method** `BuilderToolsSetSoundSet clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolsSetSoundSet deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolsSetSoundSet)`
- **ctor** `return(this.soundSetIndex == other.soundSetIndex)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.soundSetIndex)`

