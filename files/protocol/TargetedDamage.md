# protocol/TargetedDamage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/TargetedDamage.java`

## Types

### class `TargetedDamage`

```java
public class TargetedDamage
```

#### Fields

- `TargetedDamage copy`
- `return copy`
- `DamageEffects damageEffects`  
  _public_
- `ValidationResult damageEffectsResult`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int index`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int next`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `TargetedDamage obj`
- `return obj`
- `TargetedDamage other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `TargetedDamage clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `TargetedDamage deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof TargetedDamage)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public TargetedDamage()`
- **method** `public TargetedDamage(int index, @Nullable DamageEffects damageEffects, int next)`
- **method** `public TargetedDamage(@Nonnull TargetedDamage other)`
- **method** `new TargetedDamage()`
- **method** `new TargetedDamage()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.index)`
- **ctor** `writeIntLE(this.next)`

