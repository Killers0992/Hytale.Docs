# protocol/packets/buildertools/BuilderToolExtrudeAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolExtrudeAction.java`

## Types

### class `BuilderToolExtrudeAction`

```java
public class BuilderToolExtrudeAction implements Packet
```

#### Fields

- `BuilderToolExtrudeAction copy`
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
- `BuilderToolExtrudeAction obj`
- `return obj`
- `BuilderToolExtrudeAction other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int x`  
  _public_
- `int xNormal`  
  _public_
- `int y`  
  _public_
- `int yNormal`  
  _public_
- `int z`  
  _public_
- `int zNormal`  
  _public_

#### Methods / Constructors

- **method** `public BuilderToolExtrudeAction()`
- **method** `public BuilderToolExtrudeAction(int x, int y, int z, int xNormal, int yNormal, int zNormal)`
- **method** `public BuilderToolExtrudeAction(@Nonnull BuilderToolExtrudeAction other)`
- **method** `new BuilderToolExtrudeAction()`
- **method** `new BuilderToolExtrudeAction()`
- **method** `BuilderToolExtrudeAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolExtrudeAction deserialize(@Nonnull ByteBuf buf, int offset)`  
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
- **ctor** `if(obj instanceof BuilderToolExtrudeAction)`
- **ctor** `return(this.x == other.x && this.y == other.y && this.z == other.z && this.xNormal == other.xNormal && this.yNormal == other.yNormal && this.zNormal == other.zNormal)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`
- **ctor** `writeIntLE(this.z)`
- **ctor** `writeIntLE(this.xNormal)`
- **ctor** `writeIntLE(this.yNormal)`
- **ctor** `writeIntLE(this.zNormal)`

