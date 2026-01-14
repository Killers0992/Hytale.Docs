# server/core/asset/AssetRegistryLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/AssetRegistryLoader.java`

## Types

### class `AssetRegistryLoader`

```java
public class AssetRegistryLoader
```

#### Fields

- `?>>> assetClass`
- `?>>> assetClass`
- `Class assetClass`
- `Class assetClass`
- `Path assetDirectory`
- `Path assetsPath`
- `Path assetsPath`
- `?>>> assetStore`
- `?>>> assetStore`
- `BlockType> blockTypeAssetMap`
- `AssetCodec codec`
- `AssetCodec codec`
- `BsonDocument config`
- `SchemaContext context`
- `Schema definitions`
  
    /*" + store
  /* 355
- `long diff`
- `long diff`
- `long diffAll`
- `long end`
- `long end`
- `long endAll`
- `boolean failedToLoadAsset`
- `boolean failedToLoadAsset`
- `Schema.HytaleMetadata hytale`
- `int i`
- `Class idProvider`
- `String[] internal`
- `AssetStoreIterator iterator`
- `AssetStoreIterator iterator`
- `Object k`
- `AssetLoadResult loadResult`
- `?>>> loadResult`
- `HytaleLogger LOGGER`  
  _final_
- `String name`
- `String name`
- `Schema otherDefinitions`
- `Object p`
- `AssetPack pack`
- `Consumer<Packet[]> packetConsumer`
- `String path`
- `String path`
- `String path`
- `List<?> preAddedAssets`
- `List preload`
- `Schema schema`
- `Path schemaDir`
- `Schema> schemas`
- `return schemas`
- `Schema> schemas`
- `Path serverAssetDirectory`
- `Consumer<Packet> singlePacketConsumer`
- `long start`
- `long start`
- `long startAll`
- `Stream<Path> stream`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `?>> values`
- `?>> values`
- `AssetStore[] values`
- `BsonDocument vsCodeConfig`
- `BsonDocument vsCodeFiles`
- `BsonArray vsCodeSchemas`

#### Methods / Constructors

- **ctor** `add(singlePacketConsumer)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `apply(p)`
- **method** `new AssetStoreIterator(values)`
- **method** `new AssetStoreIterator(values)`
- **method** `new BlockTypeAssetMap(x$0 -> new BlockType[x$0], BlockType::getGroup)`
- **method** `new BsonArray()`
- **method** `new BsonDocument()`
- **method** `new BsonDocument()`
- **method** `new BsonDocument()`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable t)`
- **method** `new CircularDependencyException(values, iterator)`
- **method** `new CircularDependencyException(values, iterator)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `failed(true, "failed to validate assets")`
- **ctor** `failed(true, "failed to validate assets")`
- **ctor** `for(AssetStore<?, ?, ?> assetStore : values)`
- **ctor** `for(AssetStore<?, ?, ?> assetStore : values)`
- **ctor** `for(AssetStore store : values)`
- **ctor** `for(AssetStore store : values)`
- **ctor** `for(int i = 0; i < preload.size()`
- **ctor** `forEnclosingClass()`
- **method** `Schema> generateSchemas(@Nonnull SchemaContext context, @Nonnull BsonDocument vsCodeConfig)`
- **ctor** `generateSchemas(context, vsCodeConfig)`
- **ctor** `get(i)`
- **ctor** `getAssetClass()`
- **ctor** `getAssetClass()`
- **ctor** `getAssetClass()`
- **ctor** `getAssetClass()`
- **ctor** `getBaseAssetPack()`
- **ctor** `getCodec()`
- **ctor** `getCodec()`
- **ctor** `getHytale()`
- **ctor** `getIdProvider()`
- **ctor** `getPath()`
- **ctor** `getPath()`
- **ctor** `getPath()`
- **ctor** `getPreAddedAssets()`
- **ctor** `getPreAddedAssets()`
- **ctor** `getRoot()`
- **ctor** `getSimpleName()`
- **ctor** `getSimpleName()`
- **ctor** `hasFailed()`
- **ctor** `hasFailed()`
- **ctor** `if(path != null)`
- **ctor** `if(path != null)`
- **ctor** `if(idProvider != null)`
- **method** `void init()`  
  _static_
- **ctor** `join()`
- **ctor** `join()`
- **method** `void loadAssets(@Nullable LoadAssetEvent event, @Nonnull AssetPack assetPack)`  
  _static_
- **ctor** `loadAssets("Hytale:Hytale", preAddedAssets)`
- **ctor** `loadAssets0(event, assetPack)`
- **method** `void loadAssets0(@Nullable LoadAssetEvent event, @Nonnull AssetPack assetPack)`  
  _static_
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `log("Pre-adding assets...")`
- **ctor** `log("Aborted asset loading due to server shutdown!")`
- **ctor** `log("Loading assets from: %s", serverAssetDirectory)`
- **ctor** `log("Loading assets from %s", serverAssetDirectory)`
- **ctor** `log("Aborted asset loading due to server shutdown!")`
- **ctor** `log("Not generating schema due launcher assets")`
- **ctor** `log("Schema generation failed")`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `void preLoadAssets(@Nonnull LoadAssetEvent event)`  
  _static_
- **ctor** `preLoadAssets0(event)`
- **method** `void preLoadAssets0(@Nonnull LoadAssetEvent event)`  
  _static_
- **ctor** `register("Equals", EqualsTagOp.class, EqualsTagOp.CODEC)`
- **ctor** `register("And", AndPatternOp.class, AndPatternOp.CODEC)`
- **ctor** `register("Or", OrPatternOp.class, OrPatternOp.CODEC)`
- **ctor** `register("Not", NotPatternOp.class, NotPatternOp.CODEC)`
- **ctor** `remove(singlePacketConsumer)`
- **ctor** `requireNonNull(packetHandler)`
- **ctor** `requireNonNull(packetHandler)`
- **ctor** `resolve("Server")`
- **ctor** `resolve(path)`
- **ctor** `resolve(path)`
- **ctor** `resolve("Schema")`
- **method** `new SchemaContext()`
- **method** `void sendAssets(@Nonnull PacketHandler packetHandler)`  
  _static_
- **ctor** `sendAssets(packetConsumer)`
- **ctor** `setId(name + ".json")`
- **ctor** `setInternalKeys(internal)`
- **ctor** `setPath(path)`
- **ctor** `setTitle(name)`
- **ctor** `simplifyLoadBeforeDependencies()`
- **ctor** `sneakyThrow(t)`
- **ctor** `sneakyThrow(t)`
- **ctor** `toArray(x$0 -> new AssetStore[x$0])`
- **ctor** `toSchema(context)`
- **ctor** `toString()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `validateCodecDefaults()`
- **ctor** `values()`
- **ctor** `values()`
- **ctor** `walk(schemaDir, 1, new java.nio.file.FileVisitOption[0])`
- **method** `void writeSchemas(LoadAssetEvent event)`  
  _static_
  
    /*" + store
  /* 355

