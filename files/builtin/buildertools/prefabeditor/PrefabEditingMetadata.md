# builtin/buildertools/prefabeditor/PrefabEditingMetadata.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/PrefabEditingMetadata.java`

## Types

### class `PrefabEditingMetadata`

```java
public class PrefabEditingMetadata
```

#### Fields

- `Vector3i anchorEntityPosition`  
  _private_
- `UUID anchorEntityUuid`  
  _private_
- `Vector3i anchorPoint`  
  _private_
- `Holder<EntityStore> blockEntityHolder`
- `BuilderCodec<PrefabEditingMetadata> CODEC`  
  _final_
- `int deltaX`
- `int deltaY`
- `int deltaZ`
- `boolean dirty`  
  _private_
- `Ref<EntityStore> entityReference`
- `Vector3i maxPoint`  
  _private_
- `Vector3i minPoint`  
  _private_
- `Vector3i originalFileAnchor`  
  _private_
- `Vector3i pastePosition`  
  _private_
- `float PREFAB_ANCHOR_ENTITY_SCALE`  
  _final_
- `Path prefabPath`  
  _private_
- `Store<EntityStore> store`
- `TimeResource timeResource`
- `UUID uuid`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `createAnchorEntityAt(pastePosition, world)`
- **method** `void createAnchorEntityAt(@Nonnull Vector3i position, @Nonnull World world)`  
  _private_
- **ctor** `createAnchorEntityAt(newEntityPosition, world)`
- **ctor** `createAnchorEntityAt(this.anchorEntityPosition, world)`
- **method** `Vector3i getAnchorEntityPosition()`  
  _public_
- **method** `UUID getAnchorEntityUuid()`  
  _public_
- **method** `Vector3i getAnchorPoint()`  
  _public_
- **method** `Vector3i getMaxPoint()`  
  _public_
- **method** `Vector3i getMinPoint()`  
  _public_
- **method** `Vector3i getOriginalFileAnchor()`  
  _public_
- **method** `Vector3i getPastePosition()`  
  _public_
- **method** `Path getPrefabPath()`  
  _public_
- **ctor** `getRefFromUUID(this.anchorEntityUuid)`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **method** `UUID getUuid()`  
  _public_
- **ctor** `if(this.anchorEntityUuid != null)`
- **ctor** `if(this.anchorEntityPosition != null)`
- **method** `boolean isDirty()`  
  _public_
- **method** `boolean isLocationWithinPrefabBoundingBox(@Nonnull Vector3i location)`  
  _public_
- **method** `boolean isReadOnly()`  
  _public_
- **method** `public PrefabEditingMetadata(@Nonnull Path prefabPath, @Nonnull Vector3i minPoint, @Nonnull Vector3i maxPoint, @Nonnull Vector3i anchorPoint, @Nonnull Vector3i pastePosition, @Nonnull World world)`
- **method** `private PrefabEditingMetadata()`
- **ctor** `randomUUID()`
- **method** `void recreateAnchorEntity(@Nonnull World world)`  
  _public_
- **method** `void sendAnchorHighlightingPacket(@Nonnull PacketHandler displayTo)`  
  _public_
- **method** `void setAnchorPoint(@Nonnull Vector3i newEntityPosition, @Nonnull World world)`  
  _public_
- **method** `void setDirty(boolean dirty)`  
  _public_
- **method** `void setMaxPoint(Vector3i maxPoint)`
- **method** `void setMinPoint(Vector3i minPoint)`
- **method** `void setPrefabPath(@Nonnull Path prefabPath)`  
  _public_
- **method** `new Vector3i(anchorPoint.x - pastePosition.x, anchorPoint.y - pastePosition.y, anchorPoint.z - pastePosition.z)`
- **method** `new Vector3i(this.anchorPoint.x + deltaX, this.anchorPoint.y + deltaY, this.anchorPoint.z + deltaZ)`

