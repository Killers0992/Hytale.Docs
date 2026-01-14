# server/core/universe/world/meta/state/BlockMapMarkersResource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/state/BlockMapMarkersResource.java`

## Types

### class `BlockMapMarkersResource`

```java
public class BlockMapMarkersResource implements Resource<ChunkStore> /* */
```

#### Fields

- `BuilderCodec<BlockMapMarkersResource> CODEC`  
  _final_
- `BuilderCodec<BlockMapMarkerData> CODEC`  
  _final_
- `BlockMapMarkerData> entry`
- `String icon`  
  _private_
- `long key`
- `long key`
- `String markerId`  
  _private_
- `Long2ObjectMap<BlockMapMarkerData> markers`  
  _private_
- `String name`  
  _private_
- `BlockMapMarkerData>> objectIterator`
- `Vector3i position`  
  _private_
- `BlockMapMarkerData> returnMap`

#### Methods / Constructors

- **method** `void addMarker(@Nonnull Vector3i position, @Nonnull String name, @Nonnull String icon)`  
  _public_
- **method** `public BlockMapMarkerData()`
- **method** `public BlockMapMarkerData(Vector3i position, String name, String icon, String markerId)`
- **method** `public BlockMapMarkersResource(Long2ObjectMap<BlockMapMarkerData> markers)`
- **method** `public BlockMapMarkersResource()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **ctor** `getBlockMapMarkersResourceType()`
- **method** `String getIcon()`  
  _public_
- **method** `String getMarkerId()`  
  _public_
- **method** `Long2ObjectMap<BlockMapMarkerData> getMarkers()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `Vector3i getPosition()`  
  _public_
- **method** `BlockMapMarkersResource> getResourceType()`
- **ctor** `iterator()`
- **method** `new Long2ObjectOpenHashMap()`
- **ctor** `next()`
- **ctor** `pack(position)`
- **ctor** `pack(position)`
- **ctor** `remove(key)`
- **method** `void removeMarker(@Nonnull Vector3i position)`  
  _public_

### class `BlockMapMarkerData`

```java
static class BlockMapMarkerData
```

#### Fields

- `BuilderCodec<BlockMapMarkerData> CODEC`  
  _final_
- `String icon`  
  _private_
- `String markerId`  
  _private_
- `String name`  
  _private_
- `Vector3i position`  
  _private_

#### Methods / Constructors

- **method** `public BlockMapMarkerData()`
- **method** `public BlockMapMarkerData(Vector3i position, String name, String icon, String markerId)`
- **ctor** `build()`
- **method** `String getIcon()`  
  _public_
- **method** `String getMarkerId()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `Vector3i getPosition()`  
  _public_

