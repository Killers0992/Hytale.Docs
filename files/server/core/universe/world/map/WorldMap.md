# server/core/universe/world/map/WorldMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/map/WorldMap.java`

## Types

### class `WorldMap`

```java
public class WorldMap implements NetworkSerializable<UpdateWorldMap> /* */
```

#### Fields

- `Long2ObjectMap<MapImage> chunks`  
  _final_
- `int chunkX`
- `int chunkZ`
- `Long2ObjectMap.Entry<MapImage> entry`
- `int i`
- `long index`
- `MapChunk[] mapChunks`
- `ObjectIterator<Long2ObjectMap.Entry<MapImage>> objectIterator`
- `MapMarker old`
- `UpdateWorldMap packet`  
  _private_
- `MapMarker> pointsOfInterest`

#### Methods / Constructors

- **method** `void addPointOfInterest(String id, String name, String markerType, @Nonnull Vector3i pos)`  
  _public_
- **method** `void addPointOfInterest(String id, String name, String markerType, @Nonnull Vector3d pos)`  
  _public_
- **method** `void addPointOfInterest(String id, String name, String markerType, @Nonnull Transform transform)`  
  _public_
- **method** `Long2ObjectMap<MapImage> getChunks()`  
  _public_
- **ctor** `getLongKey()`
- **method** `MapMarker> getPointsOfInterest()`
- **ctor** `hasNext()`
- **method** `new IllegalArgumentException("Id " + id + " already exists!")`
- **ctor** `iterator()`
- **method** `new Long2ObjectOpenHashMap(chunks)`
- **ctor** `next()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `UpdateWorldMap toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public WorldMap(int chunks)`
- **ctor** `xOfChunkIndex(index)`
- **ctor** `zOfChunkIndex(index)`

