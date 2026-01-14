# server/core/asset/type/item/config/container/ChoiceItemDropContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/container/ChoiceItemDropContainer.java`

## Types

### class `ChoiceItemDropContainer`

```java
public class ChoiceItemDropContainer extends ItemDropContainer /* */
```

#### Fields

- `BuilderCodec<ChoiceItemDropContainer> CODEC`  
  _final_
- `IWeightedMap<ItemDropContainer> containers`  
  _protected_
- `int count`
- `< count`
- `ItemDropContainer drop`
- `int i`
- `return list`
- `int rollsMax`  
  _protected_
- `int rollsMin`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `public ChoiceItemDropContainer(ItemDropContainer[] containers, double chance)`
- **method** `public ChoiceItemDropContainer()`
- **ctor** `for(int i = 0; i < count; i++)`
- **ctor** `get(chanceProvider)`
- **method** `List<ItemDrop> getAllDrops(List<ItemDrop> list)`  
  _public_
- **ctor** `getAllDrops(list)`
- **method** `void populateDrops(List<ItemDrop> drops, DoubleSupplier chanceProvider, Set<String> droplistReferences)`  
  _protected_
- **ctor** `populateDrops(drops, chanceProvider, droplistReferences)`
- **ctor** `super(chance)`
- **method** `String toString()`  
  _public_

