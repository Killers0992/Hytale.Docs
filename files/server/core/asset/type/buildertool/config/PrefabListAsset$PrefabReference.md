# server/core/asset/type/buildertool/config/PrefabListAsset$PrefabReference.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/buildertool/config/PrefabListAsset$PrefabReference.java`

## Types

### class `PrefabReference`

```java
public class PrefabReference
```

#### Fields

- `BuilderCodec<PrefabReference> CODEC`  
  _final_
- `List<Path> prefabPaths`  
  _public_
- `boolean recursive`  
  _public_
- `PrefabListAsset.PrefabRootDirectory rootDirectory`  
  _public_
- `throw throwable`
- `String unprocessedPrefabPath`  
  _public_
- `Stream<Path> walk`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `build()`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `forEach(this.prefabPaths::add)`
- **ctor** `if(this.unprocessedPrefabPath == null)`
- **ctor** `log("Failed to process prefab path: %s", this.unprocessedPrefabPath)`
- **method** `new ObjectArrayList()`
- **method** `void processPrefabPath()`  
  _public_
- **ctor** `replace('\\', '/')`
- **ctor** `requireNonNull(this.prefabPaths)`

