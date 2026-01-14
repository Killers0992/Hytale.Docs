# protocol/packets/window/TierUpgradeAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/TierUpgradeAction.java`

## Types

### class `TierUpgradeAction`

```java
public class TierUpgradeAction extends WindowAction /* */
```

#### Fields

- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `TierUpgradeAction obj`
- `return obj`
- `TierUpgradeAction other`
- `int startPos`
- `return true`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `TierUpgradeAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `TierUpgradeAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 0 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof TierUpgradeAction)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `new TierUpgradeAction()`
- **method** `new TierUpgradeAction()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writerIndex()`

