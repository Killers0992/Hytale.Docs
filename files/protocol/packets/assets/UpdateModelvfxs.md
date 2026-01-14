# protocol/packets/assets/UpdateModelvfxs.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateModelvfxs.java`

## Types

### class `UpdateModelvfxs`

```java
public class UpdateModelvfxs implements Packet
```

#### Fields

- `UpdateModelvfxs copy`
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
- `int key`
- `ModelVFX> m`
- `int MAX_SIZE`  
  _final_
- `int maxId`  
  _public_
- `ModelVFX> modelVFXs`
- `int modelVFXsCount`
- `< modelVFXsCount`
- `int modelVFXsCount`
- `< modelVFXsCount`
- `int modelVFXsSize`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateModelvfxs obj`
- `return obj`
- `UpdateModelvfxs other`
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
- `ModelVFX val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateModelvfxs clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateModelvfxs deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("ModelVFXs", modelVFXsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for ModelVFXs")`
- **ctor** `error("ModelVFXs exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < modelVFXsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < modelVFXsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.modelVFXs != null)`
- **ctor** `if(this.modelVFXs != null)`
- **ctor** `if(modelVFXsCount < 0)`
- **ctor** `if(modelVFXsCount > 4096000)`
- **ctor** `if(this.modelVFXs != null)`
- **ctor** `if(obj instanceof UpdateModelvfxs)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ModelVFXs", modelVFXsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(modelVFXsCount)`
- **method** `public UpdateModelvfxs(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, ModelVFX> modelVFXs)`
- **method** `public UpdateModelvfxs(@Nonnull UpdateModelvfxs other)`
- **method** `new UpdateModelvfxs()`
- **method** `new UpdateModelvfxs()`
- **method** `public UpdateModelvfxs()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

