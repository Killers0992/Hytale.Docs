# server/core/asset/AssetModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/AssetModule.java`

## Types

### class `AssetModule`

```java
public class AssetModule extends JavaPlugin
```

#### Fields

- `Path absolutePath`
- `int assetCount`
- `AssetMonitor assetMonitor`  
  _private_
- `List<AssetPack> assetPacks`  
  _final_
- `Path assetsPath`
- `Path assetsPath`
- `Path assetsPath`
- `AssetStore assetStore`
- `?>>> assetStore`
- `AssetStore[] assetStores`
- `char[] buffer`
- `char[] buffer`
- `boolean enabled`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `FileSystem fileSystem`
- `FileSystem fs`
- `IWorldGen generator`
- `boolean hasLoaded`  
  _private_
- `int i`
- `int i`
- `AssetModule instance`  
  _static_
- `return instance`
- `boolean isImmutable`
- `AssetLoadResult loadResult`
- `?>>> loadResult`
- `String lowerFileName`
- `PluginManifest manifest`
- `PluginManifest manifest`
- `PluginManifest manifest`
- `PluginManifest MANIFEST`  
  _final_
- `Path manifestPath`
- `Path manifestPath`
- `HytaleServerConfig.ModConfig modConfig`
- `return null`
- `return null`
- `return null`
- `return pack`
- `AssetPack pack`
- `AssetPack pack`
- `AssetPack pack`
- `return pack`
- `String packId`
- `PluginIdentifier packIdentifier`
- `Path packLocation`
- `String path`
- `String path`
- `List<Path> paths`
- `?>> pendingAssetStores`
- `PluginManifest pluginManifest1`
- `return pluginManifest1`
- `PluginManifest pluginManifest1`
- `return pluginManifest1`
- `List<?> preAddedAssets`
- `IWorldGenProvider provider`
- `RawJsonReader rawJsonReader`
- `RawJsonReader rawJsonReader`
- `BufferedReader reader`
- `FileReader reader`
- `StringBuilder sb`
- `Path serverAssetDirectory`
- `String simpleName`
- `long start`
- `DirectoryStream<Path> stream`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `boolean valid`
- `IWorldMap worldMap`
- `IWorldMapProvider worldMapProvider`

#### Methods / Constructors

- **ctor** `add(pack)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `append(", ")`
- **method** `public AssetModule(@Nonnull JavaPluginInit init)`
- **method** `new AssetMonitor()`
- **method** `new AssetPack(packLocation, name, absolutePath, fileSystem, isImmutable, manifest)`
- **ctor** `build()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(WorldGenLoadException e)`
- **ctor** `catch(Throwable e)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `decodeJson(rawJsonReader, extraInfo)`
- **ctor** `decodeJson(rawJsonReader, extraInfo)`
- **ctor** `failed(true, "failed to validate world gen")`
- **ctor** `failed(true, "failed to validate world gen")`
- **method** `AssetPack findAssetPackForPath(Path path)`  
  _public_
- **ctor** `findAssetPackForPath(path)`
- **ctor** `for(Path path : paths)`
- **ctor** `for(AssetPack pack : this.assetPacks)`
- **ctor** `for(int i = assetStores.length - 1; i >= 0; i--)`
- **ctor** `for(AssetPack pack : this.assetPacks)`
- **ctor** `for(AssetPack pack : this.assetPacks)`
- **ctor** `for(Path packPath : stream)`
- **ctor** `for(AssetPack pack : this.assetPacks)`
- **ctor** `for(AssetPack pack : this.assetPacks)`
- **ctor** `for(int i = 0; i < this.pendingAssetStores.size()`
- **ctor** `for(AssetPack pack : this.assetPacks)`
- **method** `AssetModule get()`  
  _static_
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(packIdentifier)`
- **ctor** `getAssetCount()`
- **method** `AssetMonitor getAssetMonitor()`  
  _public_
- **ctor** `getAssetPack(name)`
- **method** `AssetPack getAssetPack(@Nonnull String name)`  
  _public_
- **method** `List<AssetPack> getAssetPacks()`  
  _public_
- **ctor** `getAssetStore()`
- **method** `AssetPack getBaseAssetPack()`  
  _public_
- **ctor** `getDefault()`
- **ctor** `getDefaultSpawnProvider(0)`
- **ctor** `getFirst()`
- **ctor** `getGenerator()`
- **ctor** `getGenerator(null)`
- **ctor** `getPath("manifest.json", new String[0])`
- **ctor** `getPath()`
- **ctor** `getPath()`
- **ctor** `getPreAddedAssets()`
- **ctor** `getSimpleName()`
- **ctor** `getWorldMapSettings()`
- **ctor** `if(this.hasLoaded)`
- **ctor** `if(this.assetMonitor != null)`
- **ctor** `if(manifest == null)`
- **ctor** `if(enabled)`
- **ctor** `if(pack == null)`
- **ctor** `if(path != null)`
- **ctor** `if(path != null)`
- **ctor** `if(generator instanceof ValidatableWorldGen)`
- **ctor** `if(generator instanceof IWorldMapProvider)`
- **method** `new IllegalStateException("LoadAssetEvent has already been dispatched")`
- **method** `void initPendingStores()`  
  _public_
- **method** `void initStore(@Nonnull AssetStore<?, ?, ?> assetStore)`  
  _private_
- **method** `boolean isAssetPathImmutable(@Nonnull Path path)`  
  _public_
- **ctor** `loadAndRegisterPack(path)`
- **ctor** `loadAndRegisterPack(packPath)`
- **method** `void loadAndRegisterPack(Path packPath)`  
  _private_
- **ctor** `loadAssets(event, pack)`
- **ctor** `loadAssets("Hytale:Hytale", preAddedAssets)`
- **method** `PluginManifest loadPackManifest(Path packPath)`  
  _private_
- **ctor** `loadPackManifest(packPath)`
- **ctor** `loadPacksFromDirectory(PluginManager.MODS_PATH)`
- **ctor** `loadPacksFromDirectory(modsPath)`
- **method** `void loadPacksFromDirectory(Path modsPath)`  
  _private_
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `log("Not running asset watcher because --disable-file-watcher was set")`
- **ctor** `log("Asset monitor enabled!")`
- **ctor** `log("Failed to create asset monitor!")`
- **ctor** `log("Loading packs from directory: %s", modsPath)`
- **ctor** `log("Failed to load mods from: %s", modsPath)`
- **ctor** `log("Failed to load manifest for pack at %s", packPath)`
- **ctor** `log("Skipped disabled pack: %s", packId)`
- **ctor** `log("Tried to unregister non-existent asset pack: %s", name)`
- **ctor** `log("Failed to load default world gen!")`
- **ctor** `log("Failed to load default world gen!")`
- **ctor** `nanoTime()`
- **ctor** `newBufferedReader(manifestPath, StandardCharsets.UTF_8)`
- **ctor** `newDirectoryStream(modsPath)`
- **ctor** `normalize()`
- **ctor** `normalize()`
- **ctor** `normalize()`
- **method** `void onNewStore(@Nonnull RegisterAssetStoreEvent event)`  
  _private_
- **method** `void onRemoveStore(@Nonnull RemoveAssetStoreEvent event)`  
  _private_
- **method** `new PluginIdentifier(manifest)`
- **ctor** `preLoadAssets(event)`
- **method** `new RawJsonReader(reader, buffer)`
- **method** `new RawJsonReader(reader, buffer)`
- **ctor** `register(LoadAssetEvent.class, AssetModule::validateWorldGen)`
- **ctor** `register(RegisterAssetStoreEvent.class, this::onNewStore)`
- **ctor** `register(RemoveAssetStoreEvent.class, this::onRemoveStore)`
- **ctor** `registerGlobal(BootEvent.class, event -> { /* */ StringBuilder sb = new StringBuilder("Total Loaded Assets: ")`
- **ctor** `registerPack(packId, packPath, manifest)`
- **method** `void registerPack(@Nonnull String name, @Nonnull Path path, @Nonnull PluginManifest manifest)`  
  _public_
- **ctor** `remove(pack)`
- **ctor** `removeFileMonitor(assetsPath)`
- **ctor** `resolve("manifest.json")`
- **ctor** `resolve(path)`
- **ctor** `resolve("Server")`
- **ctor** `resolve(path)`
- **ctor** `resolve(path)`
- **method** `void setup()`  
  _protected_
- **method** `void shutdown()`  
  _protected_
- **ctor** `shutdown()`
- **ctor** `sneakyThrow(e)`
- **ctor** `sneakyThrow(e)`
- **ctor** `sneakyThrow(e)`
- **ctor** `super(init)`
- **ctor** `toLowerCase()`
- **ctor** `toString()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **method** `void unregisterPack(@Nonnull String name)`  
  _public_
- **ctor** `validate()`
- **ctor** `validateCodecDefaults()`
- **method** `void validateWorldGen(@Nonnull LoadAssetEvent event)`  
  _static_
- **ctor** `valuesOf(Options.ASSET_DIRECTORY)`

