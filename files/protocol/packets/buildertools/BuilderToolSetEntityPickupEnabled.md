# protocol/packets/buildertools/BuilderToolSetEntityPickupEnabled.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolSetEntityPickupEnabled.java`

## Types

### class `BuilderToolSetEntityPickupEnabled`

```java
public class BuilderToolSetEntityPickupEnabled implements Packet /* */
```

#### Fields

- `BuilderToolSetEntityPickupEnabled copy`
- `return copy`
- `boolean enabled`  
  _public_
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
- `BuilderToolSetEntityPickupEnabled obj`
- `return obj`
- `BuilderToolSetEntityPickupEnabled other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolSetEntityPickupEnabled()`
- **method** `public BuilderToolSetEntityPickupEnabled(int entityId, boolean enabled)`
- **method** `public BuilderToolSetEntityPickupEnabled(@Nonnull BuilderToolSetEntityPickupEnabled other)`
- **method** `new BuilderToolSetEntityPickupEnabled()`
- **method** `new BuilderToolSetEntityPickupEnabled()`
- **method** `BuilderToolSetEntityPickupEnabled clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolSetEntityPickupEnabled deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolSetEntityPickupEnabled)`
- **ctor** `return(this.entityId == other.entityId && this.enabled == other.enabled)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.enabled ? 1 : 0)`
- **ctor** `writeIntLE(this.entityId)`

