# protocol/packets/assets/UpdateRecipes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateRecipes.java`

## Types

### class `UpdateRecipes`

```java
public class UpdateRecipes implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `UpdateRecipes copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `CraftingRecipe> m`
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
- `UpdateRecipes obj`
- `return obj`
- `UpdateRecipes other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `CraftingRecipe> recipes`
- `int recipesCount`
- `< recipesCount`
- `int recipesCount`
- `< recipesCount`
- `int recipesOffset`
- `int recipesOffsetSlot`
- `int recipesSize`
- `String[] removedRecipes`  
  _public_
- `int removedRecipesCount`
- `< removedRecipesCount`
- `int removedRecipesCount`
- `< removedRecipesCount`
- `int removedRecipesOffset`
- `int removedRecipesOffsetSlot`
- `int removedRecipesSize`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `UpdateType type`  
  _public_
- `CraftingRecipe val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("RemovedRecipes", removedRecipesCount, 4096000)`
- **ctor** `arrayTooLong("RemovedRecipes", this.removedRecipes.length, 4096000)`
- **method** `UpdateRecipes clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateRecipes deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("Recipes", recipesCount, 4096000)`
- **ctor** `duplicateKey("recipes", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 10 bytes")`
- **ctor** `error("Invalid offset for Recipes")`
- **ctor** `error("Offset out of bounds for Recipes")`
- **ctor** `error("Invalid dictionary count for Recipes")`
- **ctor** `error("Recipes exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid offset for RemovedRecipes")`
- **ctor** `error("Offset out of bounds for RemovedRecipes")`
- **ctor** `error("Invalid array count for RemovedRecipes")`
- **ctor** `error("RemovedRecipes exceeds max length 4096000")`
- **ctor** `error("Invalid string length in RemovedRecipes")`
- **ctor** `error("Buffer overflow reading string in RemovedRecipes")`
- **ctor** `for(int i = 0; i < recipesCount; i++)`
- **ctor** `for(int i = 0; i < removedRecipesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < recipesCount; i++)`
- **ctor** `for(int i = 0; i < removedRecipesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.type)`
- **ctor** `hashCode(this.recipes)`
- **ctor** `if(this.removedRecipes != null)`
- **ctor** `if(this.recipes != null)`
- **ctor** `if(this.removedRecipes != null)`
- **ctor** `if(recipesOffset < 0)`
- **ctor** `if(recipesCount < 0)`
- **ctor** `if(recipesCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(removedRecipesOffset < 0)`
- **ctor** `if(removedRecipesCount < 0)`
- **ctor** `if(removedRecipesCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(this.recipes != null)`
- **ctor** `if(obj instanceof UpdateRecipes)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, dictPos)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Recipes", recipesCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `negativeLength("RemovedRecipes", removedRecipesCount)`
- **ctor** `negativeLength("removedRecipes[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, dictPos)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, dictPos)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(recipesOffsetSlot, -1)`
- **ctor** `setIntLE(removedRecipesOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **ctor** `stringTooLong("removedRecipes[" + i + "]", strLen, 4096000)`
- **method** `public UpdateRecipes(@Nonnull UpdateType type, @Nullable Map<String, CraftingRecipe> recipes, @Nullable String[] removedRecipes)`
- **method** `public UpdateRecipes(@Nonnull UpdateRecipes other)`
- **method** `new UpdateRecipes()`
- **method** `new UpdateRecipes()`
- **method** `public UpdateRecipes()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.removedRecipes.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, item, 4096000)`

