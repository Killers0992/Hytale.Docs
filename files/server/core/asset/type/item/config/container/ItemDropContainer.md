# server/core/asset/type/item/config/container/ItemDropContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/container/ItemDropContainer.java`

## Types

### class `ItemDropContainer`

```java
abstract class ItemDropContainer implements IWeightedElement /* */
```

#### Fields

- `CodecMapCodec<ItemDropContainer> CODEC`  
  _final_
- `BuilderCodec<ItemDropContainer> DEFAULT_CODEC`  
  _final_
- `Set<String> droplistReferences`
- `ItemDropContainer[] EMPTY_ARRAY`  
  _final_
- `double weight`  
  _protected_

#### Methods / Constructors

- **ctor** `add(droplistId)`
- **ctor** `build()`
- **method** `new CodecMapCodec("Type")`
- **method** `List<ItemDrop> getAllDrops(List<ItemDrop> paramList)`  
  _abstract_
- **method** `double getWeight()`  
  _public_
- **method** `public ItemDropContainer(double weight)`
- **method** `protected ItemDropContainer()`
- **method** `void populateDrops(List<ItemDrop> drops, DoubleSupplier chanceProvider, String droplistId)`  
  _public_
- **ctor** `populateDrops(drops, chanceProvider, droplistReferences)`
- **method** `void populateDrops(List<ItemDrop> paramList, DoubleSupplier paramDoubleSupplier, Set<String> paramSet)`  
  _abstract_

