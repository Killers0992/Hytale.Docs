# protocol/packets/buildertools/BuilderToolSetEntityLight.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolSetEntityLight.java`

## Types

### class `BuilderToolSetEntityLight`

```java
public class BuilderToolSetEntityLight implements Packet
```

#### Fields

- `BuilderToolSetEntityLight copy`
- `return copy`
- `int entityId`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `ColorLight light`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `BuilderToolSetEntityLight obj`
- `return obj`
- `BuilderToolSetEntityLight other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolSetEntityLight()`
- **method** `public BuilderToolSetEntityLight(int entityId, @Nullable ColorLight light)`
- **method** `public BuilderToolSetEntityLight(@Nonnull BuilderToolSetEntityLight other)`
- **method** `new BuilderToolSetEntityLight()`
- **method** `new BuilderToolSetEntityLight()`
- **method** `BuilderToolSetEntityLight clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolSetEntityLight deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.light != null)`
- **ctor** `if(obj instanceof BuilderToolSetEntityLight)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.entityId)`
- **ctor** `writeZero(4)`

