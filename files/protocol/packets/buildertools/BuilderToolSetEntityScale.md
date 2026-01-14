# protocol/packets/buildertools/BuilderToolSetEntityScale.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolSetEntityScale.java`

## Types

### class `BuilderToolSetEntityScale`

```java
public class BuilderToolSetEntityScale implements Packet /* */
```

#### Fields

- `BuilderToolSetEntityScale copy`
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
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolSetEntityScale obj`
- `return obj`
- `BuilderToolSetEntityScale other`
- `int PACKET_ID`  
  _final_
- `float scale`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolSetEntityScale()`
- **method** `public BuilderToolSetEntityScale(int entityId, float scale)`
- **method** `public BuilderToolSetEntityScale(@Nonnull BuilderToolSetEntityScale other)`
- **method** `new BuilderToolSetEntityScale()`
- **method** `new BuilderToolSetEntityScale()`
- **method** `BuilderToolSetEntityScale clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolSetEntityScale deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolSetEntityScale)`
- **ctor** `return(this.entityId == other.entityId && this.scale == other.scale)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.scale)`
- **ctor** `writeIntLE(this.entityId)`

