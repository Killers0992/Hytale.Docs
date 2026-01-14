# builtin/adventure/objectives/config/task/BlockTagOrItemIdField.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/task/BlockTagOrItemIdField.java`

## Types

### class `BlockTagOrItemIdField`

```java
public class BlockTagOrItemIdField
```

#### Fields

- `String blockTag`  
  _protected_
- `int blockTagIndex`  
  _protected_
- `BuilderCodec<BlockTagOrItemIdField> CODEC`  
  _final_
- `return false`
- `return false`
- `return false`
- `String itemId`  
  _protected_
- `int result`
- `return result`
- `BlockTagOrItemIdField that`
- `return true`

#### Methods / Constructors

- **method** `public BlockTagOrItemIdField(String blockTag, String itemId)`
- **method** `protected BlockTagOrItemIdField()`
- **ctor** `build()`
- **method** `void consumeItemStacks(@Nonnull ItemContainer container, int quantity)`  
  _public_
- **ctor** `contains(blockTypeToCheck)`
- **ctor** `equals(blockTypeToCheck)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `fail("One and only one of BlockTag or ItemId must be set!")`
- **method** `int getBlockTagIndex()`  
  _public_
- **method** `String getItemId()`  
  _public_
- **ctor** `getOrCreateTagIndex(blockTagOrItemIdField.blockTag)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.itemId != null)`
- **ctor** `if(this.itemId != null)`
- **method** `else if(this.blockTagIndex != Integer.MIN_VALUE)`
- **method** `boolean isBlockTypeIncluded(String blockTypeToCheck)`  
  _public_
- **ctor** `removeTag(this.blockTagIndex, quantity)`
- **method** `String toString()`  
  _public_

