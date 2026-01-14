# server/core/inventory/ItemStack.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/ItemStack.java`

## Types

### class `ItemStack`

```java
public class ItemStack implements NetworkSerializable<ItemWithAllMetadata> /* */
```

#### Fields

- `String BLOCK_STATE`  
  _final_
- `BsonValue bsonValue`
- `BsonValue bsonValue`
- `ItemWithAllMetadata cachedPacket`  
  _private_
- `BsonDocument clonedMeta`
- `BsonDocument clonedMeta`
- `BuilderCodec<ItemStack> CODEC`  
  _final_
- `double durability`  
  _protected_
- `ItemStack EMPTY`  
  _final_
- `ItemStack[] EMPTY_ARRAY`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `Item item`
- `Item item`
- `return item`
- `String itemId`  
  _protected_
- `ItemStack itemStack`
- `double maxDurability`  
  _protected_
- `double maxDurability`
- `BsonDocument metadata`  
  _protected_
- `String newItemId`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `boolean overrideDroppedItemAnimation`  
  _protected_
- `ItemWithAllMetadata packet`
- `int quantity`  
  _protected_
- `int quantity`
- `int result`
- `return result`
- `long temp`
- `return this`
- `return true`
- `data TT`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `decode(bsonValue)`
- **ctor** `decode(bsonValue)`
- **ctor** `doubleToLongBits(this.durability)`
- **ctor** `doubleToLongBits(this.maxDurability)`
- **ctor** `equals("Empty")`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `ItemStack fromPacket(@Nullable ItemQuantity packet)`  
  _static_
- **ctor** `get(key)`
- **ctor** `get(key)`
- **ctor** `getAsset(this.itemId)`
- **method** `String getBlockKey()`  
  _public_
- **ctor** `getDefaultValue()`
- **method** `double getDurability()`  
  _public_
- **method** `T getFromMetadataOrDefault(@Nonnull String key, @Nonnull BuilderCodec<T> codec)`
- **method** `T getFromMetadataOrNull(@Nonnull KeyedCodec<T> keyedCodec)`
- **method** `T getFromMetadataOrNull(@Nonnull String key, @Nonnull Codec<T> codec)`
- **ctor** `getItem()`
- **method** `Item getItem()`  
  _public_
- **method** `String getItemId()`  
  _public_
- **ctor** `getItemIdForState(state)`
- **ctor** `getMaxDurability()`
- **method** `double getMaxDurability()`  
  _public_
- **method** `BsonDocument getMetadata()`  
  _public_
- **ctor** `getOrNull(this.metadata)`
- **method** `boolean getOverrideDroppedItemAnimation()`  
  _public_
- **method** `int getQuantity()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `if(quantity <= 0)`
- **ctor** `if(itemId == null)`
- **method** `new IllegalArgumentException("itemId cannot be null!")`
- **method** `new IllegalArgumentException("itemId cannot be BlockTypeKey.EMPTY!")`
- **method** `new IllegalArgumentException("Invalid state: " + state)`
- **method** `boolean isBroken()`  
  _public_
- **method** `boolean isEmpty()`  
  _public_
- **method** `boolean isEmpty(@Nullable ItemStack itemFrom)`  
  _static_
- **method** `boolean isEquivalentType(@Nullable ItemStack itemStack)`  
  _public_
- **method** `boolean isEquivalentType(@Nullable ItemStack a, ItemStack b)`  
  _static_
- **method** `boolean isSameItemType(@Nullable ItemStack a, @Nullable ItemStack b)`  
  _static_
- **method** `boolean isStackableWith(@Nullable ItemStack itemStack)`  
  _public_
- **method** `boolean isStackableWith(@Nullable ItemStack a, ItemStack b)`  
  _static_
- **method** `boolean isUnbreakable()`  
  _public_
- **method** `boolean isValid()`  
  _public_
- **method** `public ItemStack(@Nonnull String itemId, int quantity, @Nullable BsonDocument metadata)`
- **method** `public ItemStack(@Nonnull String itemId, int quantity, double durability, double maxDurability, @Nullable BsonDocument metadata)`
- **method** `public ItemStack(@Nonnull String itemId)`
- **method** `public ItemStack(@Nonnull String itemId, int quantity)`
- **method** `new ItemStack(this.itemId, this.quantity, maxDurability, maxDurability, this.metadata)`
- **method** `new ItemStack(newItemId, this.quantity, this.durability, this.maxDurability, this.metadata)`
- **method** `new ItemStack(this.itemId, quantity, this.durability, this.maxDurability, this.metadata)`
- **method** `new ItemStack(this.itemId, this.quantity, this.durability, this.maxDurability, metadata)`
- **method** `new ItemStack(this.itemId, this.quantity, this.durability, this.maxDurability, clonedMeta)`
- **method** `new ItemStack(packet.itemId, quantity, null)`
- **method** `protected ItemStack()`
- **method** `new ItemWithAllMetadata()`
- **ctor** `put(key, bsonValue)`
- **ctor** `remove(key)`
- **ctor** `return(this.maxDurability <= 0.0D)`
- **ctor** `return(this.durability == 0.0D)`
- **method** `void setOverrideDroppedItemAnimation(boolean b)`  
  _public_
- **ctor** `this(itemId, quantity, metadata)`
- **ctor** `this(itemId, 1)`
- **ctor** `this(itemId, quantity, null)`
- **method** `ItemWithAllMetadata toPacket()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `ItemStack withDurability(double durability)`  
  _public_
- **method** `return withDurability(this.durability + inc)`
- **method** `ItemStack withIncreasedDurability(double inc)`  
  _public_
- **method** `ItemStack withMaxDurability(double maxDurability)`  
  _public_
- **method** `ItemStack withMetadata(@Nullable BsonDocument metadata)`  
  _public_
- **method** `ItemStack withMetadata(@Nonnull KeyedCodec<T> keyedCodec, @Nullable T data)`
- **method** `ItemStack withMetadata(@Nonnull String key, @Nonnull Codec<T> codec, @Nullable T data)`
- **method** `ItemStack withMetadata(@Nonnull String key, @Nullable BsonValue bsonValue)`  
  _public_
- **method** `ItemStack withQuantity(int quantity)`  
  _public_
- **method** `ItemStack withRestoredDurability(double maxDurability)`  
  _public_
- **method** `ItemStack withState(@Nonnull String state)`  
  _public_

### class `Metadata`

```java
static class Metadata
```

#### Fields

- `String BLOCK_STATE`  
  _final_

