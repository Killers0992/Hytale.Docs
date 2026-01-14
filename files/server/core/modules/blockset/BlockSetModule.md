# server/core/modules/blockset/BlockSetModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/blockset/BlockSetModule.java`

## Types

### class `BlockSetModule`

```java
public class BlockSetModule extends JavaPlugin
```

#### Fields

- `BlockSet blockSet`
- `BlockSetLookupTable blockSetLookupTable`  
  _private_
- `BlockSet> blockSets`
- `IntSet catSet`
- `return false`
- `return false`
- `Int2ObjectMap<IntSet> flattenedBlockSets`  
  _private_
- `Int2ObjectOpenHashMap<IntSet> flattenedSets`
- `boolean[] found`
- `int i`
- `IntSet ids`
- `int index`
- `int index`
- `BlockSetModule INSTANCE`  
  _static_
- `return INSTANCE`
- `IntOpenHashSet intOpenHashSet`
- `PluginManifest MANIFEST`  
  _final_
- `IntSet> object2ObjectMap`
- `String parent`
- `int parentIndex`
- `IntOpenHashSet result`
- `return result`
- `IntSet s`
- `IntSet s`
- `IntOpenHashSet set`
- `IntOpenHashSet set`
- `IntSet tIntSet`
- `Int2ObjectMap<IntSet> unmodifiableFlattenedBlockSets`  
  _private_

#### Methods / Constructors

- **ctor** `accept(catSet)`
- **ctor** `accept(intOpenHashSet)`
- **ctor** `accept(tIntSet)`
- **ctor** `accept(ids)`
- **method** `boolean blockInSet(int set, int blockId)`  
  _public_
- **method** `boolean blockInSet(int set, @Nullable BlockType blockType)`  
  _public_
- **method** `boolean blockInSet(int set, @Nullable String blockTypeKey)`  
  _public_
- **method** `public BlockSetModule(@Nonnull JavaPluginInit module)`
- **ctor** `build()`
- **ctor** `computeIfAbsent(parentIndex, s -> { /* */ IntOpenHashSet set = createSet(parent, lookupTable, flattenedSets)`
- **method** `void consume(@Nullable String[] values, @Nonnull Map<String, IntSet> map, String typeString, @Nonnull Consumer<IntSet> addAll)`  
  _private_
- **method** `void consume(@Nullable String[][] values, @Nonnull BlockSetLookupTable lookupTable, @Nonnull Consumer<IntSet> addAll)`  
  _private_
- **ctor** `consumeCategory(s, addAll, lookupTable)`
- **method** `void consumeCategory(@Nullable String[] categories, @Nonnull Consumer<IntSet> predicate, @Nonnull BlockSetLookupTable lookupTable)`  
  _private_
- **ctor** `consumeEntry(s, addAll, map, typeString)`
- **method** `void consumeEntry(@Nonnull String name, @Nonnull Consumer<IntSet> predicate, @Nonnull Map<String, IntSet> nameIdMap, String typeString)`  
  _private_
- **ctor** `contains(index)`
- **method** `IntOpenHashSet createSet(@Nonnull BlockSet blockSet, @Nonnull BlockSetLookupTable lookupTable, @Nonnull Int2ObjectMap<IntSet> flattenedSets)`  
  _private_
- **method** `IntOpenHashSet createSet(String name, @Nonnull BlockSetLookupTable lookupTable, @Nonnull Int2ObjectMap<IntSet> flattenedSets)`  
  _private_
- **method** `return createSet(blockSet, lookupTable, flattenedSets)`
- **ctor** `flattenBlockSets(this.blockSetLookupTable)`
- **ctor** `flattenBlockSets(this.blockSetLookupTable)`
- **method** `Int2ObjectMap<IntSet> flattenBlockSets(@Nonnull BlockSetLookupTable lookupTable)`  
  _private_
- **ctor** `for(String s : values)`
- **ctor** `for(String[] s : values)`
- **ctor** `for(int i = 1; i < categories.length; i++)`
- **ctor** `get(index)`
- **ctor** `get(name)`
- **ctor** `get(categories[0])`
- **ctor** `get(categories[i])`
- **ctor** `get(name)`
- **ctor** `get(set)`
- **ctor** `get(set)`
- **ctor** `getAssetMap()`
- **method** `Int2ObjectMap<IntSet> getBlockSets()`  
  _public_
- **ctor** `getCategoryIdMap()`
- **ctor** `getIndex(s)`
- **ctor** `getIndex(parent)`
- **ctor** `getIndex(blockTypeKey)`
- **method** `BlockSetModule getInstance()`  
  _static_
- **ctor** `getParent()`
- **ctor** `if(tIntSet == null)`
- **ctor** `if(values != null)`
- **ctor** `if(values != null)`
- **ctor** `if(blockSet == null)`
- **ctor** `if(catSet == null)`
- **ctor** `if(categories.length == 1)`
- **ctor** `if(catSet == null)`
- **ctor** `if(!found[0])`
- **ctor** `if(ids == null)`
- **method** `new IllegalArgumentException("Unknown key! " + s)`
- **method** `new IllegalArgumentException("Unknown key! " + parent)`
- **method** `new IllegalArgumentException("Unknown key! " + blockTypeKey)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new IntOpenHashSet()`
- **method** `new IntOpenHashSet()`
- **ctor** `log("Creating block sets: Failed to find block set '%s'", name)`
- **ctor** `log("Creating block sets: '%s' does not match any block category", categories[0])`
- **ctor** `log("Creating block sets: '%s' does not match any block category", categories[i])`
- **ctor** `log("Creating block sets: '%s' does not match any %s", name, typeString)`
- **ctor** `log("Creating block sets: Failed to find %s '%s'", typeString, name)`
- **method** `void onBlockSetsChanged(LoadedAssetsEvent<String, BlockSet, DefaultAssetMap<String, BlockSet>> event)`  
  _private_
- **method** `void onBlockTypesChanged(@Nonnull LoadedAssetsEvent<String, BlockType, BlockTypeAssetMap<String, BlockType>> event)`  
  _private_
- **ctor** `put(index, set)`
- **ctor** `register(LoadedAssetsEvent.class, BlockType.class, this::onBlockTypesChanged)`
- **ctor** `register(LoadedAssetsEvent.class, BlockSet.class, this::onBlockSetsChanged)`
- **ctor** `requireNonNull(result)`
- **ctor** `requireNonNull(result)`
- **ctor** `requireNonNull(result)`
- **ctor** `requireNonNull(result)`
- **ctor** `requireNonNull(result)`
- **ctor** `requireNonNull(result)`
- **ctor** `requireNonNull(result)`
- **ctor** `requireNonNull(result)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(module)`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `unmodifiable(this.flattenedBlockSets)`
- **ctor** `unmodifiable(this.flattenedBlockSets)`
- **ctor** `unmodifiable(this.flattenedBlockSets)`

