# protocol/DeployableConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/DeployableConfig.java`

## Types

### class `DeployableConfig`

```java
public class DeployableConfig
```

#### Fields

- `boolean allowPlaceOnWalls`  
  _public_
- `DeployableConfig copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `Model model`  
  _public_
- `int modelOffset`
- `int modelOffsetSlot`
- `Model modelPreview`  
  _public_
- `int modelPreviewOffset`
- `int modelPreviewOffsetSlot`
- `ValidationResult modelPreviewResult`
- `ValidationResult modelResult`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `DeployableConfig obj`
- `return obj`
- `DeployableConfig other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `DeployableConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `public DeployableConfig()`
- **method** `public DeployableConfig(@Nullable Model model, @Nullable Model modelPreview, boolean allowPlaceOnWalls)`
- **method** `public DeployableConfig(@Nonnull DeployableConfig other)`
- **method** `new DeployableConfig()`
- **method** `new DeployableConfig()`
- **method** `DeployableConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 10 bytes")`
- **ctor** `error("Invalid offset for Model")`
- **ctor** `error("Offset out of bounds for Model")`
- **ctor** `error("Invalid offset for ModelPreview")`
- **ctor** `error("Offset out of bounds for ModelPreview")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.model != null)`
- **ctor** `if(this.modelPreview != null)`
- **ctor** `if(modelOffset < 0)`
- **ctor** `if(modelPreviewOffset < 0)`
- **ctor** `if(obj instanceof DeployableConfig)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(modelOffsetSlot, -1)`
- **ctor** `setIntLE(modelPreviewOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.allowPlaceOnWalls ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

