# server/spawning/world/component/ChunkSpawnedNPCData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/component/ChunkSpawnedNPCData.java`

## Types

### class `ChunkSpawnedNPCData`

```java
public class ChunkSpawnedNPCData implements Component<ChunkStore> /* */
```

#### Fields

- `Environment> assetMap`
- `BuilderCodec<ChunkSpawnedNPCData> CODEC`  
  _final_
- `ChunkSpawnedNPCData data`
- `return data`
- `Object2DoubleMap.Entry<String> entry`
- `Int2DoubleMap.Entry entry`
- `Environment environment`
- `Int2DoubleMap environmentSpawnCounts`  
  _final_
- `int index`
- `String key`
- `String key`
- `Int2DoubleMap map`
- `Object2DoubleOpenHashMap<String> map`
- `ObjectIterator<Object2DoubleMap.Entry<String>> objectIterator`
- `ObjectIterator<Int2DoubleMap.Entry> objectIterator`

#### Methods / Constructors

- **ctor** `build()`
- **method** `new ChunkSpawnedNPCData()`
- **ctor** `clear()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `get(environment)`
- **ctor** `getAssetMap()`
- **ctor** `getChunkSpawnedNPCDataComponentType()`
- **method** `ChunkSpawnedNPCData> getComponentType()`
- **method** `double getEnvironmentSpawnCount(int environment)`  
  _public_
- **ctor** `getId()`
- **ctor** `getIndexOrUnknown(key, "Failed to find environment '%s' while deserializing spawned NPC data", new Object[] { key })`
- **ctor** `getKey()`
- **method** `new Int2DoubleOpenHashMap()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `new Object2DoubleOpenHashMap()`
- **ctor** `put(environment, count)`
- **method** `void setEnvironmentSpawnCount(int environment, double count)`  
  _public_

