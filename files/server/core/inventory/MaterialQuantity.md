# server/core/inventory/MaterialQuantity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/MaterialQuantity.java`

## Types

### class `MaterialQuantity`

```java
public class MaterialQuantity implements NetworkSerializable<MaterialQuantity>
```

#### Fields

- `BuilderCodec<MaterialQuantity> CODEC`  
  _final_
- `MaterialQuantity[] EMPTY_ARRAY`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `String itemId`  
  _protected_
- `BsonDocument metadata`  
  _protected_
- `return null`
- `return null`
- `MaterialQuantity packet`
- `return packet`
- `int quantity`  
  _protected_
- `String resourceTypeId`  
  _protected_
- `int result`
- `return result`
- `String tag`  
  _protected_
- `int tagIndex`  
  _protected_
- `MaterialQuantity that`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `MaterialQuantity clone(int quantity)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `String getItemId()`  
  _public_
- **method** `BsonDocument getMetadata()`  
  _public_
- **ctor** `getOrCreateTagIndex(materialQuantity.tag)`
- **method** `int getQuantity()`  
  _public_
- **method** `String getResourceTypeId()`  
  _public_
- **method** `int getTagIndex()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `new IllegalArgumentException("itemId, resourceTypeId and tag cannot all be null!")`
- **method** `new IllegalArgumentException("quantity " + quantity + " must be >0!")`
- **method** `new ItemStack(this.itemId, this.quantity, this.metadata)`
- **method** `public MaterialQuantity(@Nullable String itemId, @Nullable String resourceTypeId, @Nullable String tag, int quantity, BsonDocument metadata)`
- **method** `new MaterialQuantity(this.itemId, this.resourceTypeId, this.tag, quantity, this.metadata)`
- **method** `new MaterialQuantity()`
- **method** `protected MaterialQuantity()`
- **method** `new ResourceQuantity(this.resourceTypeId, this.quantity)`
- **method** `ItemStack toItemStack()`  
  _public_
- **method** `MaterialQuantity toPacket()`  
  _public_
- **method** `ResourceQuantity toResource()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_

