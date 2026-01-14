# protocol/packets/interface_/UpdateKnownRecipes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/UpdateKnownRecipes.java`

## Types

### class `UpdateKnownRecipes`

```java
public class UpdateKnownRecipes implements Packet /* */
```

#### Fields

- `UpdateKnownRecipes copy`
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
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `CraftingRecipe> known`
- `int knownCount`
- `< knownCount`
- `int knownCount`
- `< knownCount`
- `int knownSize`
- `CraftingRecipe> m`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateKnownRecipes obj`
- `return obj`
- `UpdateKnownRecipes other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `CraftingRecipe val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateKnownRecipes clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateKnownRecipes deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Known", knownCount, 4096000)`
- **ctor** `duplicateKey("known", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.known, other.known)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid dictionary count for Known")`
- **ctor** `error("Known exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < knownCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < knownCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.known })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.known != null)`
- **ctor** `if(this.known != null)`
- **ctor** `if(knownCount < 0)`
- **ctor** `if(knownCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(this.known != null)`
- **ctor** `if(obj instanceof UpdateKnownRecipes)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Known", knownCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(knownCount)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **method** `public UpdateKnownRecipes()`
- **method** `public UpdateKnownRecipes(@Nullable Map<String, CraftingRecipe> known)`
- **method** `public UpdateKnownRecipes(@Nonnull UpdateKnownRecipes other)`
- **method** `new UpdateKnownRecipes()`
- **method** `new UpdateKnownRecipes()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

