# protocol/packets/window/CraftRecipeAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/CraftRecipeAction.java`

## Types

### class `CraftRecipeAction`

```java
public class CraftRecipeAction extends WindowAction /* */
```

#### Fields

- `CraftRecipeAction copy`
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
- `CraftRecipeAction obj`
- `return obj`
- `CraftRecipeAction other`
- `int pos`
- `int pos`
- `int pos`
- `int quantity`  
  _public_
- `String recipeId`  
  _public_
- `int recipeIdLen`
- `int recipeIdLen`
- `int recipeIdVarLen`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `CraftRecipeAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `public CraftRecipeAction()`
- **method** `public CraftRecipeAction(@Nullable String recipeId, int quantity)`
- **method** `public CraftRecipeAction(@Nonnull CraftRecipeAction other)`
- **method** `new CraftRecipeAction()`
- **method** `new CraftRecipeAction()`
- **method** `CraftRecipeAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid string length for RecipeId")`
- **ctor** `error("RecipeId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading RecipeId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(recipeIdLen < 0)`
- **ctor** `if(recipeIdLen > 4096000)`
- **ctor** `if(obj instanceof CraftRecipeAction)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("RecipeId", recipeIdLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.recipeId)`
- **ctor** `stringTooLong("RecipeId", recipeIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.quantity)`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.recipeId, 4096000)`

