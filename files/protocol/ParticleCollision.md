# protocol/ParticleCollision.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ParticleCollision.java`

## Types

### class `ParticleCollision`

```java
public class ParticleCollision
```

#### Fields

- `ParticleCollisionAction action`  
  _public_
- `ParticleCollisionBlockType blockType`  
  _public_
- `ParticleCollision copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ParticleCollision obj`
- `return obj`
- `ParticleCollision other`
- `ParticleRotationInfluence particleRotationInfluence`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ParticleCollision clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ParticleCollision deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 3 bytes")`
- **ctor** `hash(new Object[] { this.blockType, this.action, this.particleRotationInfluence })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ParticleCollision)`
- **method** `public ParticleCollision(@Nonnull ParticleCollisionBlockType blockType, @Nonnull ParticleCollisionAction action, @Nonnull ParticleRotationInfluence particleRotationInfluence)`
- **method** `public ParticleCollision(@Nonnull ParticleCollision other)`
- **method** `new ParticleCollision()`
- **method** `new ParticleCollision()`
- **method** `public ParticleCollision()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

