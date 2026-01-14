# builtin/tagset/TagSetPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/tagset/TagSetPlugin.java`

## Types

### class `TagSetPlugin`

```java
public class TagSetPlugin extends JavaPlugin
```

#### Fields

- `Int2ObjectMap<IntSet> flattenedSets`  
  _private_
- `return instance`
- `TagSetPlugin instance`  
  _static_
- `TagSetLookup> lookups`
- `TagSetLookupTable<T> lookupTable`
- `IntSet set`

#### Methods / Constructors

- **ctor** `contains(tagIndex)`
- **method** `TagSetPlugin get()`  
  _static_
- **method** `TagSetLookup get(Class<T> clazz)`
- **ctor** `get(tagSet)`
- **ctor** `get(tagSet)`
- **method** `IntSet getSet(int tagSet)`  
  _public_
- **ctor** `if(set == null)`
- **method** `new IllegalArgumentException("Attempting to access a tagset which does not exist!")`
- **method** `void putAssetSets(@Nonnull Map<String, T> tagSetAssets, @Nonnull Object2IntMap<String> tagSetIndexMap, @Nonnull Object2IntMap<String> tagIndexMap)`
- **ctor** `registerTagSetType(NPCGroup.class)`
- **method** `void registerTagSetType(Class<T> clazz)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `boolean tagInSet(int tagSet, int tagIndex)`  
  _public_
- **method** `public TagSetPlugin(@Nonnull JavaPluginInit init)`

### class `TagSetLookup`

```java
static class TagSetLookup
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

