# protocol/Modifier.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Modifier.java`

## Types

### class `Modifier`

```java
public class Modifier
```

#### Fields

- `float amount`  
  _public_
- `CalculationType calculationType`  
  _public_
- `Modifier copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Modifier obj`
- `return obj`
- `Modifier other`
- `ModifierTarget target`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Modifier clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Modifier deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `getFloatLE(offset + 2)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Modifier)`
- **method** `public Modifier(@Nonnull ModifierTarget target, @Nonnull CalculationType calculationType, float amount)`
- **method** `public Modifier(@Nonnull Modifier other)`
- **method** `new Modifier()`
- **method** `new Modifier()`
- **method** `public Modifier()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.amount)`

