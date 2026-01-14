# protocol/packets/assets/UpdateHitboxCollisionConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateHitboxCollisionConfig.java`

## Types

### class `UpdateHitboxCollisionConfig`

```java
public class UpdateHitboxCollisionConfig implements Packet
```

#### Fields

- `UpdateHitboxCollisionConfig copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `HitboxCollisionConfig> hitboxCollisionConfigs`
- `int hitboxCollisionConfigsCount`
- `< hitboxCollisionConfigsCount`
- `int hitboxCollisionConfigsCount`
- `< hitboxCollisionConfigsCount`
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int key`
- `HitboxCollisionConfig> m`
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
- `UpdateHitboxCollisionConfig obj`
- `return obj`
- `UpdateHitboxCollisionConfig other`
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
- `HitboxCollisionConfig val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateHitboxCollisionConfig clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeSize()`  
  _public_
- **method** `UpdateHitboxCollisionConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("HitboxCollisionConfigs", hitboxCollisionConfigsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for HitboxCollisionConfigs")`
- **ctor** `error("HitboxCollisionConfigs exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < hitboxCollisionConfigsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < hitboxCollisionConfigsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hitboxCollisionConfigs != null)`
- **ctor** `if(hitboxCollisionConfigsCount < 0)`
- **ctor** `if(hitboxCollisionConfigsCount > 4096000)`
- **ctor** `if(this.hitboxCollisionConfigs != null)`
- **ctor** `if(obj instanceof UpdateHitboxCollisionConfig)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("HitboxCollisionConfigs", hitboxCollisionConfigsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(hitboxCollisionConfigsCount)`
- **method** `public UpdateHitboxCollisionConfig(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, HitboxCollisionConfig> hitboxCollisionConfigs)`
- **method** `public UpdateHitboxCollisionConfig(@Nonnull UpdateHitboxCollisionConfig other)`
- **method** `new UpdateHitboxCollisionConfig()`
- **method** `new UpdateHitboxCollisionConfig()`
- **method** `public UpdateHitboxCollisionConfig()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

