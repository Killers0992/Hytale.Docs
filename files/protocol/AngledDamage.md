# protocol/AngledDamage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AngledDamage.java`

## Types

### class `AngledDamage`

```java
public class AngledDamage
```

#### Fields

- `double angle`  
  _public_
- `double angleDistance`  
  _public_
- `AngledDamage copy`
- `return copy`
- `DamageEffects damageEffects`  
  _public_
- `ValidationResult damageEffectsResult`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `AngledDamage obj`
- `return obj`
- `AngledDamage other`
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

- **method** `public AngledDamage()`
- **method** `public AngledDamage(double angle, double angleDistance, @Nullable DamageEffects damageEffects, int next)`
- **method** `public AngledDamage(@Nonnull AngledDamage other)`
- **method** `new AngledDamage()`
- **method** `new AngledDamage()`
- **method** `AngledDamage clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AngledDamage deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 21 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getDoubleLE(offset + 1)`
- **ctor** `getDoubleLE(offset + 9)`
- **ctor** `getIntLE(offset + 17)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AngledDamage)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeDoubleLE(this.angle)`
- **ctor** `writeDoubleLE(this.angleDistance)`
- **ctor** `writeIntLE(this.next)`

