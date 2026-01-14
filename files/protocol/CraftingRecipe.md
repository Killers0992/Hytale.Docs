# protocol/CraftingRecipe.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/CraftingRecipe.java`

## Types

### class `CraftingRecipe`

```java
public class CraftingRecipe
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `BenchRequirement[] benchRequirement`  
  _public_
- `int benchRequirementCount`
- `< benchRequirementCount`
- `int benchRequirementCount`
- `< benchRequirementCount`
- `int benchRequirementOffset`
- `int benchRequirementOffsetSlot`
- `int benchRequirementSize`
- `CraftingRecipe copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `MaterialQuantity[] inputs`  
  _public_
- `int inputsCount`
- `< inputsCount`
- `int inputsCount`
- `< inputsCount`
- `int inputsOffset`
- `int inputsOffsetSlot`
- `int inputsSize`
- `boolean knowledgeRequired`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `CraftingRecipe obj`
- `return obj`
- `CraftingRecipe other`
- `MaterialQuantity[] outputs`  
  _public_
- `int outputsCount`
- `< outputsCount`
- `int outputsCount`
- `< outputsCount`
- `int outputsOffset`
- `int outputsOffsetSlot`
- `int outputsSize`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int pos4`
- `MaterialQuantity primaryOutput`  
  _public_
- `int primaryOutputOffset`
- `int primaryOutputOffsetSlot`
- `ValidationResult primaryOutputResult`
- `int requiredMemoriesLevel`  
  _public_
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `ValidationResult structResult`
- `ValidationResult structResult`
- `ValidationResult structResult`
- `float timeSeconds`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`

#### Methods / Constructors

- **ctor** `arrayTooLong("Inputs", inputsCount, 4096000)`
- **ctor** `arrayTooLong("Outputs", outputsCount, 4096000)`
- **ctor** `arrayTooLong("BenchRequirement", benchRequirementCount, 4096000)`
- **ctor** `arrayTooLong("Inputs", this.inputs.length, 4096000)`
- **ctor** `arrayTooLong("Outputs", this.outputs.length, 4096000)`
- **ctor** `arrayTooLong("BenchRequirement", this.benchRequirement.length, 4096000)`
- **method** `CraftingRecipe clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `public CraftingRecipe(@Nullable String id, @Nullable MaterialQuantity[] inputs, @Nullable MaterialQuantity[] outputs, @Nullable MaterialQuantity primaryOutput, @Nullable BenchRequirement[] benchRequirement, boolean knowledgeRequired, float timeSeconds, int requiredMemoriesLevel)`
- **method** `public CraftingRecipe()`
- **method** `public CraftingRecipe(@Nonnull CraftingRecipe other)`
- **method** `new CraftingRecipe()`
- **method** `new CraftingRecipe()`
- **method** `CraftingRecipe deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, varPos3)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 30 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Inputs")`
- **ctor** `error("Offset out of bounds for Inputs")`
- **ctor** `error("Invalid array count for Inputs")`
- **ctor** `error("Inputs exceeds max length 4096000")`
- **ctor** `error("Invalid offset for Outputs")`
- **ctor** `error("Offset out of bounds for Outputs")`
- **ctor** `error("Invalid array count for Outputs")`
- **ctor** `error("Outputs exceeds max length 4096000")`
- **ctor** `error("Invalid offset for PrimaryOutput")`
- **ctor** `error("Offset out of bounds for PrimaryOutput")`
- **ctor** `error("Invalid offset for BenchRequirement")`
- **ctor** `error("Offset out of bounds for BenchRequirement")`
- **ctor** `error("Invalid array count for BenchRequirement")`
- **ctor** `error("BenchRequirement exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < inputsCount; i++)`
- **ctor** `for(int i = 0; i < outputsCount; i++)`
- **ctor** `for(int i = 0; i < benchRequirementCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < inputsCount; i++)`
- **ctor** `for(int i = 0; i < outputsCount; i++)`
- **ctor** `for(int i = 0; i < benchRequirementCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.primaryOutput)`
- **ctor** `hashCode(this.knowledgeRequired)`
- **ctor** `hashCode(this.timeSeconds)`
- **ctor** `hashCode(this.requiredMemoriesLevel)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.inputs != null)`
- **ctor** `if(this.outputs != null)`
- **ctor** `if(this.primaryOutput != null)`
- **ctor** `if(this.benchRequirement != null)`
- **ctor** `if(this.inputs != null)`
- **ctor** `if(this.outputs != null)`
- **ctor** `if(this.benchRequirement != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(inputsOffset < 0)`
- **ctor** `if(inputsCount < 0)`
- **ctor** `if(inputsCount > 4096000)`
- **ctor** `if(outputsOffset < 0)`
- **ctor** `if(outputsCount < 0)`
- **ctor** `if(outputsCount > 4096000)`
- **ctor** `if(primaryOutputOffset < 0)`
- **ctor** `if(benchRequirementOffset < 0)`
- **ctor** `if(benchRequirementCount < 0)`
- **ctor** `if(benchRequirementCount > 4096000)`
- **ctor** `if(obj instanceof CraftingRecipe)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, varPos4)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buf, pos4)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Inputs", inputsCount)`
- **ctor** `negativeLength("Outputs", outputsCount)`
- **ctor** `negativeLength("BenchRequirement", benchRequirementCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos4)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos4)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(inputsOffsetSlot, -1)`
- **ctor** `setIntLE(outputsOffsetSlot, -1)`
- **ctor** `setIntLE(primaryOutputOffsetSlot, -1)`
- **ctor** `setIntLE(benchRequirementOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.inputs.length)`
- **ctor** `write(buf, this.outputs.length)`
- **ctor** `write(buf, this.benchRequirement.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.knowledgeRequired ? 1 : 0)`
- **ctor** `writeFloatLE(this.timeSeconds)`
- **ctor** `writeIntLE(this.requiredMemoriesLevel)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`

