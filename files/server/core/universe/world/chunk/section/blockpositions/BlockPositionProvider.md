# server/core/universe/world/chunk/section/blockpositions/BlockPositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/blockpositions/BlockPositionProvider.java`

## Types

### class `BlockPositionProvider`

```java
public class BlockPositionProvider implements Component<ChunkStore>
```

#### Fields

- `Int2ObjectMap<List<IBlockPositionData>> blockData`  
  _final_
- `List<IBlockPositionData> data`
- `IBlockPositionData entry`
- `double entryY`
- `int i`
- `short lightChangeCounter`  
  _final_
- `Vector3d pos`
- `double range2`
- `BitSet searchedBlockSets`  
  _final_
- `return this`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `add(entry)`
- **method** `public BlockPositionProvider(@Nonnull BitSet blockSets, @Nullable Int2ObjectOpenHashMap<List<IBlockPositionData>> data, short lightChangeCounter)`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `void findBlocks(@Nonnull List<IBlockPositionData> resultList, int blockSet, double range, double yRange, @Nonnull Ref<EntityStore> ref, @Nullable BiPredicate<IBlockPositionData, T> filter, T obj, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `for(int i = 0; i < data.size()`
- **ctor** `forEach(listConsumer::accept)`
- **method** `void forEachBlockSet(@Nonnull IntObjectConsumer<List<IBlockPositionData>> listConsumer)`  
  _public_
- **ctor** `get(i)`
- **ctor** `getBlockPositionProviderComponentType()`
- **method** `BlockPositionProvider> getComponentType()`
- **ctor** `getOrDefault(blockSet, null)`
- **ctor** `getPosition()`
- **method** `BitSet getSearchedBlockSets()`  
  _public_
- **ctor** `getYCentre()`
- **ctor** `if(data != null)`
- **method** `boolean isStale(int currentBlockSet, @Nonnull BlockSection section)`  
  _public_
- **ctor** `requireNonNull(listConsumer)`

