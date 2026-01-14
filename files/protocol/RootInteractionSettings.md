# protocol/RootInteractionSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RootInteractionSettings.java`

## Types

### class `RootInteractionSettings`

```java
public class RootInteractionSettings
```

#### Fields

- `boolean allowSkipChainOnClick`  
  _public_
- `InteractionCooldown cooldown`  
  _public_
- `ValidationResult cooldownResult`
- `RootInteractionSettings copy`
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
- `RootInteractionSettings obj`
- `return obj`
- `RootInteractionSettings other`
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

- **method** `RootInteractionSettings clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `RootInteractionSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof RootInteractionSettings)`
- **method** `public RootInteractionSettings()`
- **method** `public RootInteractionSettings(boolean allowSkipChainOnClick, @Nullable InteractionCooldown cooldown)`
- **method** `public RootInteractionSettings(@Nonnull RootInteractionSettings other)`
- **method** `new RootInteractionSettings()`
- **method** `new RootInteractionSettings()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.allowSkipChainOnClick ? 1 : 0)`

