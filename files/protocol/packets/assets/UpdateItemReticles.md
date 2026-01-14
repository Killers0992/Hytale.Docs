# protocol/packets/assets/UpdateItemReticles.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateItemReticles.java`

## Types

### class `UpdateItemReticles`

```java
public class UpdateItemReticles implements Packet
```

#### Fields

- `UpdateItemReticles copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `ItemReticleConfig> itemReticleConfigs`
- `int itemReticleConfigsCount`
- `< itemReticleConfigsCount`
- `int itemReticleConfigsCount`
- `< itemReticleConfigsCount`
- `int itemReticleConfigsSize`
- `int key`
- `ItemReticleConfig> m`
- `int MAX_SIZE`  
  _final_
- `int maxId`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateItemReticles obj`
- `return obj`
- `UpdateItemReticles other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `UpdateType type`  
  _public_
- `ItemReticleConfig val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateItemReticles clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateItemReticles deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("ItemReticleConfigs", itemReticleConfigsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for ItemReticleConfigs")`
- **ctor** `error("ItemReticleConfigs exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < itemReticleConfigsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < itemReticleConfigsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.itemReticleConfigs != null)`
- **ctor** `if(this.itemReticleConfigs != null)`
- **ctor** `if(itemReticleConfigsCount < 0)`
- **ctor** `if(itemReticleConfigsCount > 4096000)`
- **ctor** `if(this.itemReticleConfigs != null)`
- **ctor** `if(obj instanceof UpdateItemReticles)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemReticleConfigs", itemReticleConfigsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(itemReticleConfigsCount)`
- **method** `public UpdateItemReticles(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, ItemReticleConfig> itemReticleConfigs)`
- **method** `public UpdateItemReticles(@Nonnull UpdateItemReticles other)`
- **method** `new UpdateItemReticles()`
- **method** `new UpdateItemReticles()`
- **method** `public UpdateItemReticles()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

