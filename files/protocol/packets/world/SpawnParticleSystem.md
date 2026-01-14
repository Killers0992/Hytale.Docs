# protocol/packets/world/SpawnParticleSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SpawnParticleSystem.java`

## Types

### class `SpawnParticleSystem`

```java
public class SpawnParticleSystem implements Packet /* */
```

#### Fields

- `Color color`  
  _public_
- `SpawnParticleSystem copy`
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
- `byte nullBits`
- `byte nullBits`
- `SpawnParticleSystem obj`
- `return obj`
- `SpawnParticleSystem other`
- `int PACKET_ID`  
  _final_
- `String particleSystemId`  
  _public_
- `int particleSystemIdLen`
- `int particleSystemIdLen`
- `int particleSystemIdVarLen`
- `int pos`
- `int pos`
- `int pos`
- `Position position`  
  _public_
- `Direction rotation`  
  _public_
- `float scale`  
  _public_
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SpawnParticleSystem clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SpawnParticleSystem deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 25)`
- **ctor** `deserialize(buf, offset + 41)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 44 bytes")`
- **ctor** `error("Invalid string length for ParticleSystemId")`
- **ctor** `error("ParticleSystemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ParticleSystemId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 37)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.position != null)`
- **ctor** `if(this.rotation != null)`
- **ctor** `if(this.color != null)`
- **ctor** `if(particleSystemIdLen < 0)`
- **ctor** `if(particleSystemIdLen > 4096000)`
- **ctor** `if(obj instanceof SpawnParticleSystem)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ParticleSystemId", particleSystemIdLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `public SpawnParticleSystem(@Nullable String particleSystemId, @Nullable Position position, @Nullable Direction rotation, float scale, @Nullable Color color)`
- **method** `public SpawnParticleSystem()`
- **method** `public SpawnParticleSystem(@Nonnull SpawnParticleSystem other)`
- **method** `new SpawnParticleSystem()`
- **method** `new SpawnParticleSystem()`
- **ctor** `stringSize(this.particleSystemId)`
- **ctor** `stringTooLong("ParticleSystemId", particleSystemIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.scale)`
- **ctor** `writeVarString(buf, this.particleSystemId, 4096000)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(3)`

