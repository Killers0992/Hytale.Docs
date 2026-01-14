# builtin/buildertools/prefabeditor/PrefabEditSession.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/PrefabEditSession.java`

## Types

### class `PrefabEditSession`

```java
public class PrefabEditSession implements Resource<EntityStore> /* */
```

#### Fields

- `BuilderCodec<PrefabEditSession> CODEC`  
  _final_
- `return false`
- `String fileName`
- `PrefabEditingMetadata> loadedPrefabMetadata`
- `return null`
- `return null`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `UUID playerUUID`
- `UUID playerUUID`
- `PrefabEditingMetadata prefabEditingMetadata`
- `PrefabEditingMetadata prefabEditingMetadata`
- `return prefabEditingMetadata`
- `PrefabEditSessionManager prefabEditSessionManager`
- `String prefabName`
- `UUID prefabUuid`
- `UUID> selectedPrefab`
- `BlockSelection selection`
- `Vector3i spawnPoint`  
  _private_
- `Transform transformArrivedFrom`  
  _private_
- `return true`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `UUID worldArrivedFrom`  
  _private_
- `UUID worldCreator`  
  _private_
- `String worldName`  
  _private_

#### Methods / Constructors

- **method** `void addPrefab(@Nonnull Path prefabPath, @Nonnull Vector3i minPoint, @Nonnull Vector3i maxPoint, @Nonnull Vector3i anchorPoint, @Nonnull Vector3i pastePosition)`  
  _public_
- **ctor** `assign(maxPoint)`
- **method** `boolean boundsIntersect(@Nonnull Vector3i aMin, @Nonnull Vector3i aMax, @Nonnull Vector3i bMin, @Nonnull Vector3i bMax)`  
  _static_
- **ctor** `build()`
- **method** `boolean clearSelectedPrefab(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `PrefabEditSession clone()`  
  _public_
- **method** `MapMarker createPrefabMarker(@Nonnull PrefabEditingMetadata metadata)`  
  _static_
- **method** `MapMarker[] createPrefabMarkers()`  
  _public_
- **ctor** `get(prefab)`
- **ctor** `get(playerUuid)`
- **ctor** `get(prefabUuid)`
- **method** `PrefabEditingMetadata> getLoadedPrefabMetadata()`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getPrefabEditSessionResourceType()`
- **method** `PrefabEditSession> getResourceType()`
- **method** `PrefabEditingMetadata getSelectedPrefab(@Nonnull UUID playerUuid)`  
  _public_
- **ctor** `getSelection()`
- **method** `Vector3i getSpawnPoint()`  
  _public_
- **method** `Transform getTransformArrivedFrom()`  
  _public_
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **method** `UUID getWorldArrivedFrom()`  
  _public_
- **method** `UUID getWorldCreator()`  
  _public_
- **method** `String getWorldName()`  
  _public_
- **method** `void hidePrefabAnchors(@Nonnull PacketHandler packetHandler)`  
  _public_
- **method** `void markPrefabsDirtyAtPosition(@Nonnull Vector3i position)`  
  _public_
- **method** `void markPrefabsDirtyInBounds(@Nonnull Vector3i min, @Nonnull Vector3i max)`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `public PrefabEditSession(@Nonnull String worldName, @Nonnull UUID worldCreator, @Nonnull UUID worldArrivedFrom, @Nonnull Transform transformArrivedFrom)`
- **method** `public PrefabEditSession(@Nonnull PrefabEditSession other)`
- **method** `new PrefabEditSession(this)`
- **method** `private PrefabEditSession()`
- **ctor** `replace(".prefab.json", "")`
- **ctor** `return(aMin.x <= bMax.x && aMax.x >= bMin.x && aMin.y <= bMax.y && aMax.y >= bMin.y && aMin.z <= bMax.z && aMax.z >= bMin.z)`
- **ctor** `scheduleAnchorEntityRecreation(editSession)`
- **ctor** `setDirty(true)`
- **ctor** `setDirty(true)`
- **ctor** `setDirty(true)`
- **ctor** `setMaxPoint(newMax)`
- **ctor** `setMinPoint(newMin)`
- **method** `void setSelectedPrefab(@Nonnull Ref<EntityStore> ref, @Nonnull PrefabEditingMetadata prefabEditingMetadata, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `toArray(x$0 -> new MapMarker[x$0])`
- **ctor** `toString()`
- **method** `PrefabEditingMetadata updatePrefabBounds(@Nonnull UUID prefab, @Nonnull Vector3i newMin, @Nonnull Vector3i newMax)`  
  _public_
- **method** `new Vector3i(0, 0, 0)`

