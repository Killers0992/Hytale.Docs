# protocol/InteractionSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionSettings.java`

## Types

### class `InteractionSettings`

```java
public class InteractionSettings
```

#### Fields

- `boolean allowSkipOnClick`  
  _public_
- `InteractionSettings copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `InteractionSettings obj`
- `return obj`
- `InteractionSettings other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `InteractionSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `InteractionSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof InteractionSettings)`
- **method** `public InteractionSettings()`
- **method** `public InteractionSettings(boolean allowSkipOnClick)`
- **method** `public InteractionSettings(@Nonnull InteractionSettings other)`
- **method** `new InteractionSettings()`
- **method** `new InteractionSettings()`
- **ctor** `return(this.allowSkipOnClick == other.allowSkipOnClick)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.allowSkipOnClick ? 1 : 0)`

