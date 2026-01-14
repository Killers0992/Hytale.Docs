# protocol/packets/buildertools/BuilderToolSetEntityTransform.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolSetEntityTransform.java`

## Types

### class `BuilderToolSetEntityTransform`

```java
public class BuilderToolSetEntityTransform implements Packet
```

#### Fields

- `BuilderToolSetEntityTransform copy`
- `return copy`
- `int entityId`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `ModelTransform modelTransform`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `BuilderToolSetEntityTransform obj`
- `return obj`
- `BuilderToolSetEntityTransform other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolSetEntityTransform()`
- **method** `public BuilderToolSetEntityTransform(int entityId, @Nullable ModelTransform modelTransform)`
- **method** `public BuilderToolSetEntityTransform(@Nonnull BuilderToolSetEntityTransform other)`
- **method** `new BuilderToolSetEntityTransform()`
- **method** `new BuilderToolSetEntityTransform()`
- **method** `BuilderToolSetEntityTransform clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolSetEntityTransform deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 54 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.modelTransform != null)`
- **ctor** `if(obj instanceof BuilderToolSetEntityTransform)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.entityId)`
- **ctor** `writeZero(49)`

