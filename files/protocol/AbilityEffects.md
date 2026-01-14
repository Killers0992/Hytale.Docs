# protocol/AbilityEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AbilityEffects.java`

## Types

### class `AbilityEffects`

```java
public class AbilityEffects
```

#### Fields

- `int arrLen`
- `AbilityEffects copy`
- `return copy`
- `InteractionType[] disabled`  
  _public_
- `int disabledCount`
- `< disabledCount`
- `int disabledCount`
- `int disabledVarLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AbilityEffects obj`
- `return obj`
- `AbilityEffects other`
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

- **method** `public AbilityEffects()`
- **method** `public AbilityEffects(@Nullable InteractionType[] disabled)`
- **method** `public AbilityEffects(@Nonnull AbilityEffects other)`
- **method** `new AbilityEffects()`
- **method** `new AbilityEffects()`
- **ctor** `arrayTooLong("Disabled", disabledCount, 4096000)`
- **ctor** `arrayTooLong("Disabled", this.disabled.length, 4096000)`
- **method** `AbilityEffects clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AbilityEffects deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Disabled")`
- **ctor** `error("Disabled exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Disabled")`
- **ctor** `for(int i = 0; i < disabledCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.disabled != null)`
- **ctor** `if(disabledCount < 0)`
- **ctor** `if(disabledCount > 4096000)`
- **ctor** `if(obj instanceof AbilityEffects)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Disabled", disabledCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(disabledCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.disabled.length)`
- **ctor** `writeByte(nullBits)`

