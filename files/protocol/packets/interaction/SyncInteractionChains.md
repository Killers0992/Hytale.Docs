# protocol/packets/interaction/SyncInteractionChains.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interaction/SyncInteractionChains.java`

## Types

### class `SyncInteractionChains`

```java
public class SyncInteractionChains implements Packet /* */
```

#### Fields

- `int arrLen`
- `< arrLen`
- `SyncInteractionChains copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SyncInteractionChains obj`
- `return obj`
- `SyncInteractionChains other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `ValidationResult structResult`
- `return true`
- `SyncInteractionChain[] updates`  
  _public_
- `int updatesCount`
- `< updatesCount`
- `int updatesCount`
- `< updatesCount`
- `int updatesSize`
- `int updatesVarLen`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Updates", updatesCount, 4096000)`
- **ctor** `arrayTooLong("Updates", this.updates.length, 4096000)`
- **method** `SyncInteractionChains clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `SyncInteractionChains deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 0 bytes")`
- **ctor** `error("Invalid array count for Updates")`
- **ctor** `error("Updates exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < updatesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < updatesCount; i++)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(updatesCount < 0)`
- **ctor** `if(updatesCount > 4096000)`
- **ctor** `if(obj instanceof SyncInteractionChains)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Updates", updatesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(updatesCount)`
- **method** `public SyncInteractionChains(@Nonnull SyncInteractionChain[] updates)`
- **method** `public SyncInteractionChains(@Nonnull SyncInteractionChains other)`
- **method** `new SyncInteractionChains()`
- **method** `new SyncInteractionChains()`
- **method** `public SyncInteractionChains()`
- **ctor** `toArray(x$0 -> new SyncInteractionChain[x$0])`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.updates.length)`

