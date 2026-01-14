# protocol/WorldParticle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/WorldParticle.java`

## Types

### class `WorldParticle`

```java
public class WorldParticle
```

#### Fields

- `Color color`  
  _public_
- `WorldParticle copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `WorldParticle obj`
- `return obj`
- `WorldParticle other`
- `int pos`
- `int pos`
- `int pos`
- `Vector3f positionOffset`  
  _public_
- `Direction rotationOffset`  
  _public_
- `float scale`  
  _public_
- `int size`
- `return size`
- `int sl`
- `String systemId`  
  _public_
- `int systemIdLen`
- `int systemIdLen`
- `int systemIdVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `WorldParticle clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `WorldParticle deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 8)`
- **ctor** `deserialize(buf, offset + 20)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 32 bytes")`
- **ctor** `error("Invalid string length for SystemId")`
- **ctor** `error("SystemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SystemId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.color != null)`
- **ctor** `if(this.positionOffset != null)`
- **ctor** `if(this.rotationOffset != null)`
- **ctor** `if(systemIdLen < 0)`
- **ctor** `if(systemIdLen > 4096000)`
- **ctor** `if(obj instanceof WorldParticle)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("SystemId", systemIdLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `stringSize(this.systemId)`
- **ctor** `stringTooLong("SystemId", systemIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public WorldParticle()`
- **method** `public WorldParticle(@Nullable String systemId, float scale, @Nullable Color color, @Nullable Vector3f positionOffset, @Nullable Direction rotationOffset)`
- **method** `public WorldParticle(@Nonnull WorldParticle other)`
- **method** `new WorldParticle()`
- **method** `new WorldParticle()`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.scale)`
- **ctor** `writeVarString(buf, this.systemId, 4096000)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

