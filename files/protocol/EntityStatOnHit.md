# protocol/EntityStatOnHit.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EntityStatOnHit.java`

## Types

### class `EntityStatOnHit`

```java
public class EntityStatOnHit
```

#### Fields

- `float amount`  
  _public_
- `int arrLen`
- `EntityStatOnHit copy`
- `return copy`
- `int entityStatIndex`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int MAX_SIZE`  
  _final_
- `float multiplierPerExtraEntityHit`  
  _public_
- `float[] multipliersPerEntitiesHit`  
  _public_
- `int multipliersPerEntitiesHitCount`
- `< multipliersPerEntitiesHitCount`
- `int multipliersPerEntitiesHitCount`
- `int multipliersPerEntitiesHitVarLen`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `EntityStatOnHit obj`
- `return obj`
- `EntityStatOnHit other`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("MultipliersPerEntitiesHit", multipliersPerEntitiesHitCount, 4096000)`
- **ctor** `arrayTooLong("MultipliersPerEntitiesHit", this.multipliersPerEntitiesHit.length, 4096000)`
- **method** `EntityStatOnHit clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `EntityStatOnHit deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public EntityStatOnHit()`
- **method** `public EntityStatOnHit(int entityStatIndex, float amount, @Nullable float[] multipliersPerEntitiesHit, float multiplierPerExtraEntityHit)`
- **method** `public EntityStatOnHit(@Nonnull EntityStatOnHit other)`
- **method** `new EntityStatOnHit()`
- **method** `new EntityStatOnHit()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid array count for MultipliersPerEntitiesHit")`
- **ctor** `error("MultipliersPerEntitiesHit exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading MultipliersPerEntitiesHit")`
- **ctor** `for(int i = 0; i < multipliersPerEntitiesHitCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **ctor** `getFloatLE(pos + i * 4)`
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.entityStatIndex)`
- **ctor** `hashCode(this.amount)`
- **ctor** `hashCode(this.multipliersPerEntitiesHit)`
- **ctor** `hashCode(this.multiplierPerExtraEntityHit)`
- **ctor** `if(this.multipliersPerEntitiesHit != null)`
- **ctor** `if(multipliersPerEntitiesHitCount < 0)`
- **ctor** `if(multipliersPerEntitiesHitCount > 4096000)`
- **ctor** `if(obj instanceof EntityStatOnHit)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("MultipliersPerEntitiesHit", multipliersPerEntitiesHitCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(multipliersPerEntitiesHitCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.multipliersPerEntitiesHit.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.amount)`
- **ctor** `writeFloatLE(this.multiplierPerExtraEntityHit)`
- **ctor** `writeFloatLE(item)`
- **ctor** `writeIntLE(this.entityStatIndex)`

