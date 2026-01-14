# server/core/asset/type/item/config/container/MultipleItemDropContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/container/MultipleItemDropContainer.java`

## Types

### class `MultipleItemDropContainer`

```java
public class MultipleItemDropContainer extends ItemDropContainer /* */
```

#### Fields

- `BuilderCodec<MultipleItemDropContainer> CODEC`  
  _final_
- `ItemDropContainer[] containers`  
  _protected_
- `int count`
- `< count`
- `int i`
- `return list`
- `int maxCount`  
  _protected_
- `int minCount`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < count; i++)`
- **ctor** `for(ItemDropContainer container : this.containers)`
- **ctor** `for(ItemDropContainer container : this.containers)`
- **method** `List<ItemDrop> getAllDrops(List<ItemDrop> list)`  
  _public_
- **ctor** `getAllDrops(list)`
- **method** `public MultipleItemDropContainer(ItemDropContainer[] containers, double chance, int minCount, int maxCount)`
- **method** `public MultipleItemDropContainer()`
- **method** `void populateDrops(List<ItemDrop> drops, @Nonnull DoubleSupplier chanceProvider, Set<String> droplistReferences)`  
  _protected_
- **ctor** `populateDrops(drops, chanceProvider, droplistReferences)`
- **ctor** `super(chance)`
- **method** `String toString()`  
  _public_

