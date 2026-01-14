# protocol/packets/buildertools/BuilderToolLineAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolLineAction.java`

## Types

### class `BuilderToolLineAction`

```java
public class BuilderToolLineAction implements Packet
```

#### Fields

- `BuilderToolLineAction copy`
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
- `BuilderToolLineAction obj`
- `return obj`
- `BuilderToolLineAction other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int xEnd`  
  _public_
- `int xStart`  
  _public_
- `int yEnd`  
  _public_
- `int yStart`  
  _public_
- `int zEnd`  
  _public_
- `int zStart`  
  _public_

#### Methods / Constructors

- **method** `public BuilderToolLineAction()`
- **method** `public BuilderToolLineAction(int xStart, int yStart, int zStart, int xEnd, int yEnd, int zEnd)`
- **method** `public BuilderToolLineAction(@Nonnull BuilderToolLineAction other)`
- **method** `new BuilderToolLineAction()`
- **method** `new BuilderToolLineAction()`
- **method** `BuilderToolLineAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolLineAction deserialize(@Nonnull ByteBuf buf, int offset)`  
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
- **ctor** `if(obj instanceof BuilderToolLineAction)`
- **ctor** `return(this.xStart == other.xStart && this.yStart == other.yStart && this.zStart == other.zStart && this.xEnd == other.xEnd && this.yEnd == other.yEnd && this.zEnd == other.zEnd)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.xStart)`
- **ctor** `writeIntLE(this.yStart)`
- **ctor** `writeIntLE(this.zStart)`
- **ctor** `writeIntLE(this.xEnd)`
- **ctor** `writeIntLE(this.yEnd)`
- **ctor** `writeIntLE(this.zEnd)`

