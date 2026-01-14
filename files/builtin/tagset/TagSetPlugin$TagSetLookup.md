# builtin/tagset/TagSetPlugin$TagSetLookup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/tagset/TagSetPlugin$TagSetLookup.java`

## Types

### class `TagSetLookup`

```java
public class TagSetLookup
```

#### Fields

- `Int2ObjectMap<IntSet> flattenedSets`  
  _private_
- `TagSetLookupTable<T> lookupTable`
- `IntSet set`

#### Methods / Constructors

- **ctor** `contains(tagIndex)`
- **ctor** `get(tagSet)`
- **ctor** `get(tagSet)`
- **method** `IntSet getSet(int tagSet)`  
  _public_
- **ctor** `if(set == null)`
- **method** `new IllegalArgumentException("Attempting to access a tagset which does not exist!")`
- **method** `void putAssetSets(@Nonnull Map<String, T> tagSetAssets, @Nonnull Object2IntMap<String> tagSetIndexMap, @Nonnull Object2IntMap<String> tagIndexMap)`
- **method** `boolean tagInSet(int tagSet, int tagIndex)`  
  _public_

