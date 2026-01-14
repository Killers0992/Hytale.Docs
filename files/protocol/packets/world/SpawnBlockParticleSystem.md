# protocol/packets/world/SpawnBlockParticleSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SpawnBlockParticleSystem.java`

## Types

### class `SpawnBlockParticleSystem`

```java
public class SpawnBlockParticleSystem implements Packet /* */
```

#### Fields

- `int blockId`  
  _public_
- `SpawnBlockParticleSystem copy`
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
- `SpawnBlockParticleSystem obj`
- `return obj`
- `SpawnBlockParticleSystem other`
- `int PACKET_ID`  
  _final_
- `BlockParticleEvent particleType`  
  _public_
- `Position position`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SpawnBlockParticleSystem clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SpawnBlockParticleSystem deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 6)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 30 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.position != null)`
- **ctor** `if(obj instanceof SpawnBlockParticleSystem)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public SpawnBlockParticleSystem(int blockId, @Nonnull BlockParticleEvent particleType, @Nullable Position position)`
- **method** `public SpawnBlockParticleSystem(@Nonnull SpawnBlockParticleSystem other)`
- **method** `new SpawnBlockParticleSystem()`
- **method** `new SpawnBlockParticleSystem()`
- **method** `public SpawnBlockParticleSystem()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.blockId)`
- **ctor** `writeZero(24)`

