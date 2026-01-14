# protocol/FluidParticle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/FluidParticle.java`

## Types

### class `FluidParticle`

```java
public class FluidParticle
```

#### Fields

- `Color color`  
  _public_
- `FluidParticle copy`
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
- `FluidParticle obj`
- `return obj`
- `FluidParticle other`
- `int pos`
- `int pos`
- `int pos`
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

- **method** `FluidParticle clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `FluidParticle deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `error("Invalid string length for SystemId")`
- **ctor** `error("SystemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SystemId")`
- **method** `public FluidParticle()`
- **method** `public FluidParticle(@Nullable String systemId, @Nullable Color color, float scale)`
- **method** `public FluidParticle(@Nonnull FluidParticle other)`
- **method** `new FluidParticle()`
- **method** `new FluidParticle()`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.color != null)`
- **ctor** `if(systemIdLen < 0)`
- **ctor** `if(systemIdLen > 4096000)`
- **ctor** `if(obj instanceof FluidParticle)`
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
- **ctor** `stringSize(this.systemId)`
- **ctor** `stringTooLong("SystemId", systemIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.scale)`
- **ctor** `writeVarString(buf, this.systemId, 4096000)`
- **ctor** `writeZero(3)`

