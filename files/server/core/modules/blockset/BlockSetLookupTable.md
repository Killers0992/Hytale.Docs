# server/core/modules/blockset/BlockSetLookupTable.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/blockset/BlockSetLookupTable.java`

## Types

### class `BlockSetLookupTable`

```java
public class BlockSetLookupTable
```

#### Fields

- `BlockType> assetMap`
- `IntSet> blockNameIdMap`
- `String[] categories`
- `IntSet> categoryIdMap`
- `String group`
- `IntSet> groupNameIdMap`
- `IntSet> hitboxNameIdMap`
- `String hitboxType`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index1`
- `Item item`
- `String name`
- `Object2ObjectOpenHashMap object2ObjectOpenHashMap1`
- `Object2ObjectOpenHashMap object2ObjectOpenHashMap2`
- `Object2ObjectOpenHashMap object2ObjectOpenHashMap3`
- `Object2ObjectOpenHashMap object2ObjectOpenHashMap4`

#### Methods / Constructors

- **ctor** `add(index)`
- **ctor** `add(index)`
- **ctor** `add(index1)`
- **ctor** `add(index)`
- **method** `void addAll(@Nonnull IntSet result)`  
  _public_
- **method** `public BlockSetLookupTable(@Nonnull Map<String, BlockType> blockTypeMap)`
- **ctor** `for(String category : categories)`
- **ctor** `forEach(blockName -> { /* */ int index = assetMap.getIndex(blockName)`
- **ctor** `forEach(result::addAll)`
- **ctor** `getAsset(name)`
- **ctor** `getAssetMap()`
- **method** `IntSet> getBlockNameIdMap()`
- **ctor** `getCategories()`
- **method** `IntSet> getCategoryIdMap()`
- **ctor** `getGroup()`
- **method** `IntSet> getGroupNameIdMap()`
- **method** `IntSet> getHitboxNameIdMap()`
- **ctor** `getHitboxType()`
- **ctor** `getId()`
- **ctor** `getIndex(blockTypeKey)`
- **ctor** `getIndex(blockTypeKey)`
- **ctor** `getIndex(blockTypeKey)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(index != 0)`
- **ctor** `if(index > 0)`
- **ctor** `if(index1 == Integer.MIN_VALUE)`
- **ctor** `if(item != null)`
- **ctor** `if(categories != null)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **method** `new IllegalArgumentException("Unknown key! " + blockName)`
- **method** `new IllegalArgumentException("Unknown key! " + blockTypeKey)`
- **method** `new IllegalArgumentException("Unknown key! " + blockTypeKey)`
- **method** `new IllegalArgumentException("Unknown key! " + blockTypeKey)`
- **ctor** `indexOf('|')`
- **method** `boolean isEmpty()`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `requireNonNull(result)`
- **ctor** `substring(0, index)`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `unmodifiable(tIntSet)`
- **ctor** `unmodifiable(tIntSet)`
- **ctor** `unmodifiable(tIntSet)`
- **ctor** `unmodifiable(tIntSet)`

