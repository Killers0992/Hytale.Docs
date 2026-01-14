# server/core/plugin/PluginBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/PluginBase.java`

## Types

### class `PluginBase`

```java
abstract class PluginBase implements CommandOwner /* */
```

#### Fields

- `CompletableFuture[] arrayOfCompletableFuture`
- `AssetRegistry assetRegistry`  
  _final_
- `String basePermission`  
  _final_
- `BlockStateRegistry blockStateRegistry`  
  _final_
- `ComponentRegistryProxy<ChunkStore> chunkStoreRegistry`  
  _final_
- `ClientFeatureRegistry clientFeatureRegistry`  
  _final_
- `IRegistry> codecMapRegistries`
- `CommandRegistry commandRegistry`  
  _final_
- `Config<T> config`
- `return config`
- `List<Config<?>> configs`  
  _final_
- `Path dataDirectory`  
  _final_
- `EntityRegistry entityRegistry`  
  _final_
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`  
  _final_
- `EventRegistry eventRegistry`  
  _final_
- `int i`
- `int i`
- `PluginIdentifier identifier`  
  _final_
- `boolean isPlugin`
- `JavaPlugin jp`
- `HytaleLogger logger`  
  _final_
- `PluginManifest manifest`  
  _final_
- `MetricsRegistry<PluginBase> METRICS_REGISTRY`  
  _final_
- `String notEnabledString`  
  _final_
- `return null`
- `PluginManifest pluginManifest`
- `String pluginName`
- `IRegistry registry`
- `IRegistry registry`
- `IRegistry registry`
- `CopyOnWriteArrayList<BooleanConsumer> shutdownTasks`  
  _final_
- `PluginState state`  
  _private_
- `TaskRegistry taskRegistry`  
  _final_

#### Methods / Constructors

- **ctor** `accept(shutdown)`
- **ctor** `add(config)`
- **method** `new AssetRegistry(this.shutdownTasks)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `cleanup(shutdown)`
- **method** `void cleanup(boolean shutdown)`
- **method** `new ComponentRegistryProxy(this.shutdownTasks, EntityStore.REGISTRY)`
- **method** `new ComponentRegistryProxy(this.shutdownTasks, ChunkStore.REGISTRY)`
- **method** `new Config(this.dataDirectory, name, configCodec)`
- **ctor** `for(int i = 0; i < this.configs.size()`
- **ctor** `get(pluginName + pluginName)`
- **method** `AssetRegistry getAssetRegistry()`  
  _public_
- **method** `String getBasePermission()`  
  _final_
- **method** `BlockStateRegistry getBlockStateRegistry()`  
  _public_
- **method** `ComponentRegistryProxy<ChunkStore> getChunkStoreRegistry()`  
  _public_
- **method** `ClientFeatureRegistry getClientFeatureRegistry()`  
  _public_
- **method** `C> getCodecRegistry(@Nonnull StringCodecMapCodec<T, C> mapCodec)`
- **method** `?> getCodecRegistry(@Nonnull AssetCodecMapCodec<K, T> mapCodec)`
- **method** `MapKeyMapRegistry<V> getCodecRegistry(@Nonnull MapKeyMapCodec<V> mapCodec)`
- **method** `CommandRegistry getCommandRegistry()`  
  _public_
- **ctor** `getDataDirectory()`
- **method** `Path getDataDirectory()`  
  _public_
- **method** `EntityRegistry getEntityRegistry()`  
  _public_
- **method** `ComponentRegistryProxy<EntityStore> getEntityStoreRegistry()`  
  _public_
- **method** `EventRegistry getEventRegistry()`  
  _public_
- **method** `PluginIdentifier getIdentifier()`  
  _public_
- **method** `HytaleLogger getLogger()`  
  _public_
- **method** `PluginManifest getManifest()`  
  _public_
- **ctor** `getName()`
- **method** `String getName()`  
  _public_
- **ctor** `getPluginManifest()`
- **method** `PluginState getState()`  
  _public_
- **method** `TaskRegistry getTaskRegistry()`  
  _public_
- **method** `PluginType getType()`  
  _abstract_
- **ctor** `if(this.state != PluginState.NONE && this.state != PluginState.DISABLED)`
- **method** `new IllegalStateException("Must be called before setup")`
- **method** `boolean isDisabled()`  
  _public_
- **ctor** `isDisabled()`
- **method** `boolean isEnabled()`  
  _public_
- **ctor** `load()`
- **ctor** `log("Failed to setup plugin %s", this.identifier)`
- **ctor** `log("Failed to start %s", this.identifier)`
- **ctor** `log("Failed to shutdown %s", this.identifier)`
- **method** `public PluginBase(@Nonnull PluginInit init)`
- **method** `new PluginIdentifier(pluginManifest)`
- **method** `CompletableFuture<Void> preLoad()`  
  _public_
- **ctor** `register("Builtin", plugin -> { /* */ if (plugin instanceof JavaPlugin)`
- **ctor** `return(this.state == PluginState.NONE || this.state == PluginState.DISABLED || this.state == PluginState.SHUTDOWN)`
- **ctor** `setPropagatesSentryToParent(false)`
- **ctor** `setup()`
- **method** `void setup()`  
  _protected_
- **method** `void setup0()`  
  _protected_
- **ctor** `shutdown()`
- **method** `void shutdown()`  
  _protected_
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **method** `void shutdown0(boolean shutdown)`  
  _protected_
- **ctor** `start()`
- **method** `void start()`  
  _protected_
- **method** `void start0()`  
  _protected_
- **ctor** `toLowerCase()`
- **ctor** `toString()`
- **ctor** `valueOf(false)`
- **method** `Config<T> withConfig(@Nonnull BuilderCodec<T> configCodec)`
- **method** `return withConfig("config", configCodec)`
- **method** `Config<T> withConfig(@Nonnull String name, @Nonnull BuilderCodec<T> configCodec)`

