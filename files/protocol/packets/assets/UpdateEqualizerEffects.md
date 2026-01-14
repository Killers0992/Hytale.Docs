# protocol/packets/assets/UpdateEqualizerEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateEqualizerEffects.java`

## Types

### class `UpdateEqualizerEffects`

```java
public class UpdateEqualizerEffects implements Packet
```

#### Fields

- `UpdateEqualizerEffects copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `EqualizerEffect> effects`
- `int effectsCount`
- `< effectsCount`
- `int effectsCount`
- `< effectsCount`
- `int effectsSize`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int key`
- `EqualizerEffect> m`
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
- `UpdateEqualizerEffects obj`
- `return obj`
- `UpdateEqualizerEffects other`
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
- `EqualizerEffect val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateEqualizerEffects clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateEqualizerEffects deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Effects", effectsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for Effects")`
- **ctor** `error("Effects exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < effectsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < effectsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.effects != null)`
- **ctor** `if(this.effects != null)`
- **ctor** `if(effectsCount < 0)`
- **ctor** `if(effectsCount > 4096000)`
- **ctor** `if(this.effects != null)`
- **ctor** `if(obj instanceof UpdateEqualizerEffects)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Effects", effectsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(effectsCount)`
- **method** `public UpdateEqualizerEffects(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, EqualizerEffect> effects)`
- **method** `public UpdateEqualizerEffects(@Nonnull UpdateEqualizerEffects other)`
- **method** `new UpdateEqualizerEffects()`
- **method** `new UpdateEqualizerEffects()`
- **method** `public UpdateEqualizerEffects()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

