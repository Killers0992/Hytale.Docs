# protocol/EntityEffectUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EntityEffectUpdate.java`

## Types

### class `EntityEffectUpdate`

```java
public class EntityEffectUpdate
```

#### Fields

- `EntityEffectUpdate copy`
- `return copy`
- `boolean debuff`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int id`  
  _public_
- `boolean infinite`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `EntityEffectUpdate obj`
- `return obj`
- `EntityEffectUpdate other`
- `int pos`
- `int pos`
- `int pos`
- `float remainingTime`  
  _public_
- `int size`
- `return size`
- `int sl`
- `String statusEffectIcon`  
  _public_
- `int statusEffectIconLen`
- `int statusEffectIconLen`
- `int statusEffectIconVarLen`
- `return true`
- `EffectOp type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `EntityEffectUpdate clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `EntityEffectUpdate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public EntityEffectUpdate(@Nonnull EffectOp type, int id, float remainingTime, boolean infinite, boolean debuff, @Nullable String statusEffectIcon)`
- **method** `public EntityEffectUpdate(@Nonnull EntityEffectUpdate other)`
- **method** `new EntityEffectUpdate()`
- **method** `new EntityEffectUpdate()`
- **method** `public EntityEffectUpdate()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `error("Invalid string length for StatusEffectIcon")`
- **ctor** `error("StatusEffectIcon exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading StatusEffectIcon")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(statusEffectIconLen < 0)`
- **ctor** `if(statusEffectIconLen > 4096000)`
- **ctor** `if(obj instanceof EntityEffectUpdate)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("StatusEffectIcon", statusEffectIconLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.statusEffectIcon)`
- **ctor** `stringTooLong("StatusEffectIcon", statusEffectIconLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.infinite ? 1 : 0)`
- **ctor** `writeByte(this.debuff ? 1 : 0)`
- **ctor** `writeFloatLE(this.remainingTime)`
- **ctor** `writeIntLE(this.id)`
- **ctor** `writeVarString(buf, this.statusEffectIcon, 4096000)`

