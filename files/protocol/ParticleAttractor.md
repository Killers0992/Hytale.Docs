# protocol/ParticleAttractor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ParticleAttractor.java`

## Types

### class `ParticleAttractor`

```java
public class ParticleAttractor
```

#### Fields

- `ParticleAttractor copy`
- `return copy`
- `Vector3f dampingMultiplier`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Vector3f linearAcceleration`  
  _public_
- `Vector3f linearImpulse`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `ParticleAttractor obj`
- `return obj`
- `ParticleAttractor other`
- `Vector3f position`  
  _public_
- `float radialAcceleration`  
  _public_
- `Vector3f radialAxis`  
  _public_
- `float radialImpulse`  
  _public_
- `float radialTangentAcceleration`  
  _public_
- `float radialTangentImpulse`  
  _public_
- `float radius`  
  _public_
- `float trailPositionMultiplier`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ParticleAttractor clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ParticleAttractor deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 13)`
- **ctor** `deserialize(buf, offset + 41)`
- **ctor** `deserialize(buf, offset + 61)`
- **ctor** `deserialize(buf, offset + 73)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 85 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 25)`
- **ctor** `getFloatLE(offset + 29)`
- **ctor** `getFloatLE(offset + 33)`
- **ctor** `getFloatLE(offset + 37)`
- **ctor** `getFloatLE(offset + 53)`
- **ctor** `getFloatLE(offset + 57)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.position != null)`
- **ctor** `if(this.radialAxis != null)`
- **ctor** `if(this.linearAcceleration != null)`
- **ctor** `if(this.linearImpulse != null)`
- **ctor** `if(this.dampingMultiplier != null)`
- **ctor** `if(obj instanceof ParticleAttractor)`
- **method** `public ParticleAttractor()`
- **method** `public ParticleAttractor(@Nullable Vector3f position, @Nullable Vector3f radialAxis, float trailPositionMultiplier, float radius, float radialAcceleration, float radialTangentAcceleration, @Nullable Vector3f linearAcceleration, float radialImpulse, float radialTangentImpulse, @Nullable Vector3f linearImpulse, @Nullable Vector3f dampingMultiplier)`
- **method** `public ParticleAttractor(@Nonnull ParticleAttractor other)`
- **method** `new ParticleAttractor()`
- **method** `new ParticleAttractor()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.trailPositionMultiplier)`
- **ctor** `writeFloatLE(this.radius)`
- **ctor** `writeFloatLE(this.radialAcceleration)`
- **ctor** `writeFloatLE(this.radialTangentAcceleration)`
- **ctor** `writeFloatLE(this.radialImpulse)`
- **ctor** `writeFloatLE(this.radialTangentImpulse)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

