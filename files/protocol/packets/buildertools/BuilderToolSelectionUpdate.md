# protocol/packets/buildertools/BuilderToolSelectionUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolSelectionUpdate.java`

## Types

### class `BuilderToolSelectionUpdate`

```java
public class BuilderToolSelectionUpdate implements Packet
```

#### Fields

- `BuilderToolSelectionUpdate copy`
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
- `BuilderToolSelectionUpdate obj`
- `return obj`
- `BuilderToolSelectionUpdate other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int xMax`  
  _public_
- `int xMin`  
  _public_
- `int yMax`  
  _public_
- `int yMin`  
  _public_
- `int zMax`  
  _public_
- `int zMin`  
  _public_

#### Methods / Constructors

- **method** `public BuilderToolSelectionUpdate()`
- **method** `public BuilderToolSelectionUpdate(int xMin, int yMin, int zMin, int xMax, int yMax, int zMax)`
- **method** `public BuilderToolSelectionUpdate(@Nonnull BuilderToolSelectionUpdate other)`
- **method** `new BuilderToolSelectionUpdate()`
- **method** `new BuilderToolSelectionUpdate()`
- **method** `BuilderToolSelectionUpdate clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolSelectionUpdate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 24 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 16)`
- **ctor** `getIntLE(offset + 20)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolSelectionUpdate)`
- **ctor** `return(this.xMin == other.xMin && this.yMin == other.yMin && this.zMin == other.zMin && this.xMax == other.xMax && this.yMax == other.yMax && this.zMax == other.zMax)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.xMin)`
- **ctor** `writeIntLE(this.yMin)`
- **ctor** `writeIntLE(this.zMin)`
- **ctor** `writeIntLE(this.xMax)`
- **ctor** `writeIntLE(this.yMax)`
- **ctor** `writeIntLE(this.zMax)`

