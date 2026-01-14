# server/core/prefab/selection/mask/BlockMask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/mask/BlockMask.java`

## Types

### class `BlockMask`

```java
public class BlockMask
```

#### Fields

- `BlockFilter[] allFilters`
- `String ALT_MASK_SEPARATOR`  
  _final_
- `String base`
- `String[] blocks`
- `StringBuilder builder`
- `Codec<BlockMask> CODEC`  
  _final_
- `BlockMask EMPTY`  
  _final_
- `return EMPTY`
- `return EMPTY`
- `return EMPTY`
- `return EMPTY`
- `return EMPTY`
- `String EMPTY_MASK_CHARACTER`  
  _final_
- `Int2ObjectMap.Entry<List<String>> entry`
- `boolean excluded`
- `BlockFilter filter`
- `BlockFilter[] filters`  
  _final_
- `BlockFilter[] filters`
- `BlockFilter[] filters`
- `BlockFilter.FilterType filterType`
- `Int2ObjectLinkedOpenHashMap<List<String>> groups`
- `int i`
- `int i`
- `int i`
- `int i`
- `int idx`
- `boolean inverted`  
  _private_
- `boolean inverted`
- `int key`
- `int key`
- `List<String> list`
- `String MASK_SEPARATOR`  
  _final_
- `ObjectBidirectionalIterator<Int2ObjectMap.Entry<List<String>>> objectBidirectionalIterator`
- `BlockFilter[] parsedFilters`
- `StringBuilder sb`
- `return this`
- `return this`
- `int totalFilters`

#### Methods / Constructors

- **ctor** `add(block)`
- **ctor** `append("NOT(")`
- **ctor** `append("(")`
- **ctor** `append(" AND ")`
- **ctor** `append(separator)`
- **ctor** `append(o)`
- **method** `new BlockFilter(filterType, blocks, inverted)`
- **method** `new BlockMask(BlockFilter.EMPTY_ARRAY)`
- **method** `public BlockMask(BlockFilter[] filters)`
- **method** `new BlockMask(filters)`
- **method** `new BlockMask(inputFilters)`
- **method** `new BlockMask(inputFilters)`
- **method** `new BlockMask(filters)`
- **method** `BlockMask combine(@Nullable BlockMask... masks)`  
  _static_
- **ctor** `for(BlockFilter filter : filters)`
- **ctor** `for(int i = 0; i < filters.length; i++)`
- **ctor** `for(BlockFilter filter : this.filters)`
- **ctor** `for(int i = 0; i < this.filters.length; i++)`
- **ctor** `for(Object o : elements)`
- **ctor** `for(int i = 0; i < masks.length; i++)`
- **ctor** `for(BlockMask mask : masks)`
- **ctor** `for(BlockMask mask : masks)`
- **ctor** `for(BlockFilter filter : inputFilters)`
- **method** `BlockFilter[] getFilters()`  
  _public_
- **ctor** `getIntKey()`
- **method** `return groupFilters(parsedFilters)`
- **method** `return groupFilters(allFilters)`
- **method** `BlockMask groupFilters(@Nonnull BlockFilter[] inputFilters)`  
  _static_
- **ctor** `hasNext()`
- **ctor** `if(mask != null && mask != EMPTY)`
- **method** `String informativeToString()`  
  _public_
- **method** `new Int2ObjectLinkedOpenHashMap()`
- **method** `boolean isExcluded(@Nonnull ChunkAccessor accessor, int x, int y, int z, Vector3i min, Vector3i max, int blockId)`  
  _public_
- **method** `return isExcluded(accessor, x, y, z, min, max, blockId, -1)`
- **method** `boolean isExcluded(@Nonnull ChunkAccessor accessor, int x, int y, int z, Vector3i min, Vector3i max, int blockId, int fluidId)`  
  _public_
- **method** `boolean isInverted()`  
  _public_
- **ctor** `iterator()`
- **method** `String joinElements(String separator, @Nonnull Object[] elements)`  
  _static_
- **ctor** `next()`
- **method** `BlockMask parse(@Nonnull String masks)`  
  _static_
- **method** `BlockMask parse(@Nonnull String[] masks)`  
  _static_
- **ctor** `parse(masks[i])`
- **ctor** `replace(";", ",")`
- **ctor** `return(this.inverted != excluded)`
- **method** `void setInverted(boolean inverted)`  
  _public_
- **method** `new StringBuilder()`
- **method** `new StringBuilder()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `toString()`
- **method** `BlockMask withOptions(@Nonnull BlockFilter.FilterType filterType, boolean inverted)`  
  _public_

