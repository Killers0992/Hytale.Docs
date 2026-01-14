# protocol/packets/buildertools/BuilderToolStackArea.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolStackArea.java`

## Types

### class `BuilderToolStackArea`

```java
public class BuilderToolStackArea implements Packet /* */
```

#### Fields

- `BuilderToolStackArea copy`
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
- `int numStacks`  
  _public_
- `BuilderToolStackArea obj`
- `return obj`
- `BuilderToolStackArea other`
- `int PACKET_ID`  
  _final_
- `BlockPosition selectionMax`  
  _public_
- `BlockPosition selectionMin`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int xNormal`  
  _public_
- `int yNormal`  
  _public_
- `int zNormal`  
  _public_

#### Methods / Constructors

- **method** `public BuilderToolStackArea(@Nullable BlockPosition selectionMin, @Nullable BlockPosition selectionMax, int xNormal, int yNormal, int zNormal, int numStacks)`
- **method** `public BuilderToolStackArea()`
- **method** `public BuilderToolStackArea(@Nonnull BuilderToolStackArea other)`
- **method** `new BuilderToolStackArea()`
- **method** `new BuilderToolStackArea()`
- **method** `BuilderToolStackArea clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolStackArea deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 13)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 41 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.selectionMin != null)`
- **ctor** `if(this.selectionMax != null)`
- **ctor** `if(obj instanceof BuilderToolStackArea)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.xNormal)`
- **ctor** `writeIntLE(this.yNormal)`
- **ctor** `writeIntLE(this.zNormal)`
- **ctor** `writeIntLE(this.numStacks)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

