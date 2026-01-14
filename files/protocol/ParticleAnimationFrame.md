# protocol/ParticleAnimationFrame.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ParticleAnimationFrame.java`

## Types

### class `ParticleAnimationFrame`

```java
public class ParticleAnimationFrame
```

#### Fields

- `Color color`  
  _public_
- `ParticleAnimationFrame copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Range frameIndex`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `ParticleAnimationFrame obj`
- `return obj`
- `float opacity`  
  _public_
- `ParticleAnimationFrame other`
- `RangeVector3f rotation`  
  _public_
- `RangeVector2f scale`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ParticleAnimationFrame clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ParticleAnimationFrame deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 9)`
- **ctor** `deserialize(buf, offset + 26)`
- **ctor** `deserialize(buf, offset + 51)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 58 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 54)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.frameIndex != null)`
- **ctor** `if(this.scale != null)`
- **ctor** `if(this.rotation != null)`
- **ctor** `if(this.color != null)`
- **ctor** `if(obj instanceof ParticleAnimationFrame)`
- **method** `public ParticleAnimationFrame()`
- **method** `public ParticleAnimationFrame(@Nullable Range frameIndex, @Nullable RangeVector2f scale, @Nullable RangeVector3f rotation, @Nullable Color color, float opacity)`
- **method** `public ParticleAnimationFrame(@Nonnull ParticleAnimationFrame other)`
- **method** `new ParticleAnimationFrame()`
- **method** `new ParticleAnimationFrame()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.opacity)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(17)`
- **ctor** `writeZero(25)`
- **ctor** `writeZero(3)`

