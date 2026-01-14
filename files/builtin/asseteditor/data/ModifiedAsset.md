# builtin/asseteditor/data/ModifiedAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/data/ModifiedAsset.java`

## Types

### class `ModifiedAsset`

```java
public class ModifiedAsset
```

#### Fields

- `BuilderCodec<ModifiedAsset> CODEC`  
  _final_
- `Path dataFile`  
  _public_
- `UUID lastModificationPlayerUuid`  
  _public_
- `Instant lastModificationTimestamp`  
  _public_
- `String lastModificationUsername`  
  _public_
- `Path oldPath`  
  _public_
- `Path path`  
  _public_
- `AssetState state`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getUsername()`
- **ctor** `getUuid()`
- **method** `void markEditedBy(@Nonnull EditorClient editorClient)`  
  _public_
- **ctor** `now()`
- **method** `AssetInfo toAssetInfoPacket(String assetPack)`  
  _public_

