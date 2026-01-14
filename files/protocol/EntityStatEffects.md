# protocol/EntityStatEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EntityStatEffects.java`

## Types

### class `EntityStatEffects`

```java
public class EntityStatEffects
```

#### Fields

- `int arrLen`
- `< arrLen`
- `EntityStatEffects copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `EntityStatEffects obj`
- `return obj`
- `EntityStatEffects other`
- `ModelParticle[] particles`  
  _public_
- `int particlesCount`
- `< particlesCount`
- `int particlesCount`
- `< particlesCount`
- `int particlesSize`
- `int particlesVarLen`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `int soundEventIndex`  
  _public_
- `ValidationResult structResult`
- `boolean triggerAtZero`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Particles", particlesCount, 4096000)`
- **ctor** `arrayTooLong("Particles", this.particles.length, 4096000)`
- **method** `EntityStatEffects clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `EntityStatEffects deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `public EntityStatEffects()`
- **method** `public EntityStatEffects(boolean triggerAtZero, int soundEventIndex, @Nullable ModelParticle[] particles)`
- **method** `public EntityStatEffects(@Nonnull EntityStatEffects other)`
- **method** `new EntityStatEffects()`
- **method** `new EntityStatEffects()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid array count for Particles")`
- **ctor** `error("Particles exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < particlesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < particlesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 2)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.triggerAtZero)`
- **ctor** `hashCode(this.soundEventIndex)`
- **ctor** `if(this.particles != null)`
- **ctor** `if(this.particles != null)`
- **ctor** `if(particlesCount < 0)`
- **ctor** `if(particlesCount > 4096000)`
- **ctor** `if(obj instanceof EntityStatEffects)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Particles", particlesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(particlesCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.particles.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.triggerAtZero ? 1 : 0)`
- **ctor** `writeIntLE(this.soundEventIndex)`

