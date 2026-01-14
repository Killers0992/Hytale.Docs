# protocol/InteractionChainData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionChainData.java`

## Types

### class `InteractionChainData`

```java
public class InteractionChainData
```

#### Fields

- `BlockPosition blockPosition`  
  _public_
- `InteractionChainData copy`
- `return copy`
- `int entityId`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String hitDetail`  
  _public_
- `int hitDetailLen`
- `int hitDetailLen`
- `int hitDetailVarLen`
- `Vector3f hitLocation`  
  _public_
- `Vector3f hitNormal`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `InteractionChainData obj`
- `return obj`
- `InteractionChainData other`
- `int pos`
- `int pos`
- `int pos`
- `UUID proxyId`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int targetSlot`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `InteractionChainData clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `InteractionChainData deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 21)`
- **ctor** `deserialize(buf, offset + 33)`
- **ctor** `deserialize(buf, offset + 49)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 61 bytes")`
- **ctor** `error("Invalid string length for HitDetail")`
- **ctor** `error("HitDetail exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading HitDetail")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 45)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hitLocation != null)`
- **ctor** `if(this.blockPosition != null)`
- **ctor** `if(this.hitNormal != null)`
- **ctor** `if(hitDetailLen < 0)`
- **ctor** `if(hitDetailLen > 4096000)`
- **ctor** `if(obj instanceof InteractionChainData)`
- **method** `public InteractionChainData(int entityId, @Nonnull UUID proxyId, @Nullable Vector3f hitLocation, @Nullable String hitDetail, @Nullable BlockPosition blockPosition, int targetSlot, @Nullable Vector3f hitNormal)`
- **method** `public InteractionChainData(@Nonnull InteractionChainData other)`
- **method** `new InteractionChainData()`
- **method** `new InteractionChainData()`
- **method** `public InteractionChainData()`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("HitDetail", hitDetailLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readUUID(buf, offset + 5)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `stringSize(this.hitDetail)`
- **ctor** `stringTooLong("HitDetail", hitDetailLen, 4096000)`
- **method** `new UUID(0L, 0L)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.entityId)`
- **ctor** `writeIntLE(this.targetSlot)`
- **ctor** `writeUUID(buf, this.proxyId)`
- **ctor** `writeVarString(buf, this.hitDetail, 4096000)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

