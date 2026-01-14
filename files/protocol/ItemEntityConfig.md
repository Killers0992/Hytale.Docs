# protocol/ItemEntityConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemEntityConfig.java`

## Types

### class `ItemEntityConfig`

```java
public class ItemEntityConfig
```

#### Fields

- `ItemEntityConfig copy`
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
- `ItemEntityConfig obj`
- `return obj`
- `ItemEntityConfig other`
- `Color particleColor`  
  _public_
- `String particleSystemId`  
  _public_
- `int particleSystemIdLen`
- `int particleSystemIdLen`
- `int particleSystemIdVarLen`
- `int pos`
- `int pos`
- `int pos`
- `boolean showItemParticles`  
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

- **method** `ItemEntityConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ItemEntityConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid string length for ParticleSystemId")`
- **ctor** `error("ParticleSystemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ParticleSystemId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.particleColor != null)`
- **ctor** `if(particleSystemIdLen < 0)`
- **ctor** `if(particleSystemIdLen > 4096000)`
- **ctor** `if(obj instanceof ItemEntityConfig)`
- **method** `public ItemEntityConfig()`
- **method** `public ItemEntityConfig(@Nullable String particleSystemId, @Nullable Color particleColor, boolean showItemParticles)`
- **method** `public ItemEntityConfig(@Nonnull ItemEntityConfig other)`
- **method** `new ItemEntityConfig()`
- **method** `new ItemEntityConfig()`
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
- **ctor** `stringSize(this.particleSystemId)`
- **ctor** `stringTooLong("ParticleSystemId", particleSystemIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.showItemParticles ? 1 : 0)`
- **ctor** `writeVarString(buf, this.particleSystemId, 4096000)`
- **ctor** `writeZero(3)`

