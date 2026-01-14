# protocol/packets/entities/SpawnModelParticles.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/entities/SpawnModelParticles.java`

## Types

### class `SpawnModelParticles`

```java
public class SpawnModelParticles implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `SpawnModelParticles copy`
- `return copy`
- `int entityId`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `ModelParticle[] modelParticles`  
  _public_
- `int modelParticlesCount`
- `< modelParticlesCount`
- `int modelParticlesCount`
- `< modelParticlesCount`
- `int modelParticlesSize`
- `int modelParticlesVarLen`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `SpawnModelParticles obj`
- `return obj`
- `SpawnModelParticles other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `ValidationResult structResult`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("ModelParticles", modelParticlesCount, 4096000)`
- **ctor** `arrayTooLong("ModelParticles", this.modelParticles.length, 4096000)`
- **method** `SpawnModelParticles clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `SpawnModelParticles deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid array count for ModelParticles")`
- **ctor** `error("ModelParticles exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < modelParticlesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < modelParticlesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.entityId)`
- **ctor** `if(this.modelParticles != null)`
- **ctor** `if(this.modelParticles != null)`
- **ctor** `if(modelParticlesCount < 0)`
- **ctor** `if(modelParticlesCount > 4096000)`
- **ctor** `if(obj instanceof SpawnModelParticles)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ModelParticles", modelParticlesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(modelParticlesCount)`
- **method** `public SpawnModelParticles()`
- **method** `public SpawnModelParticles(int entityId, @Nullable ModelParticle[] modelParticles)`
- **method** `public SpawnModelParticles(@Nonnull SpawnModelParticles other)`
- **method** `new SpawnModelParticles()`
- **method** `new SpawnModelParticles()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.modelParticles.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.entityId)`

