# server/core/plugin/PluginManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/PluginManager.java`

## Types

### class `PluginManager`

```java
public class PluginManager
```

#### Fields

- `PluginManifest[] arrayOfPluginManifest1`
- `PluginManifest> availablePlugins`
- `byte b`
- `boolean bool`
- `return bool`
- `boolean bool`
- `return bool`
- `boolean bool`
- `return bool`
- `Boolean bool`
- `return bool`
- `Boolean bool1`
- `return bool1`
- `PluginBridgeClassLoader bridgeClassLoader`  
  _final_
- `char[] buffer`
- `char[] buffer`
- `char[] buffer`
- `char[] buffer`
- `char[] buffer`
- `char[] buffer`
- `ClassLoader classLoader`
- `PluginClassLoader classLoader`
- `ClassLoader classLoader`
- `PluginClassLoader classLoader`
- `PluginClassLoader classLoader`
- `PluginClassLoader> classLoaders`
- `URL classpathUrl`
- `URL classpathUrl`
- `URLConnection connection`
- `PluginClassLoader corePluginClassLoader`  
  _final_
- `List<PendingLoadPlugin> corePlugins`  
  _final_
- `Set<PluginIdentifier> dependenciesOnManifest`
- `PluginManifest dependency`
- `PluginBase dependency`
- `PluginSetupEvent> dispatch`
- `boolean enabled`
- `SemverRange expectedVersion`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `CompletableFuture<Void> future`
- `int i`
- `int i`
- `int i`
- `< i`
- `PluginIdentifier identifier`
- `PluginIdentifier identifier`
- `PluginIdentifier identifier`
- `PluginManager instance`  
  _static_
- `return instance`
- `Iterator<PendingLoadPlugin> iterator`
- `JarURLConnection jarURLConnection`
- `JavaPlugin javaPlugin`
- `JavaPlugin javaPlugin`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `PluginBase loadedBase`
- `boolean loadExternalPlugins`  
  _final_
- `PluginBase> loading`
- `List<PendingLoadPlugin> loadOrder`  
  _private_
- `ReentrantReadWriteLock lock`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `PluginManifest manifest`
- `PluginManifest manifest`
- `PluginManifest manifest`
- `PluginManifest manifest`
- `PluginManifest manifest`
- `PluginManifest manifest`
- `PluginManifest manifest`
- `PluginManifest[] manifests`
- `PluginManifest[] manifests`
- `URL manifestsUrl`
- `URL manifestsUrl`
- `HashSet<URL> manifestUrls`
- `HashSet<URL> manifestUrls`
- `MetricsRegistry<PluginManager> METRICS_REGISTRY`  
  _final_
- `HytaleServerConfig.ModConfig modConfig`
- `HytaleServerConfig.ModConfig modConfig`
- `Path MODS_PATH`  
  _final_
- `String msg`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList<PluginBase> objectArrayList`
- `Path path`
- `Path path`
- `Path path`
- `Path path`
- `Path path`
- `PendingLoadPlugin> pending`
- `PendingLoadPlugin pendingDependency`
- `PendingLoadJavaPlugin pendingLoadJavaPlugin`
- `return pendingLoadJavaPlugin`
- `PendingLoadJavaPlugin pendingLoadJavaPlugin`
- `PendingLoadJavaPlugin pendingLoadJavaPlugin`
- `PendingLoadPlugin pendingLoadPlugin`
- `PendingLoadPlugin plugin`
- `PluginBase plugin`
- `PluginBase plugin`
- `PluginBase plugin`
- `PluginBase plugin`
- `PendingLoadJavaPlugin plugin`
- `PendingLoadJavaPlugin plugin`
- `PendingLoadJavaPlugin plugin`
- `PluginBase plugin`
- `PluginBase plugin`
- `PluginBase plugin`
- `PendingLoadJavaPlugin plugin`
- `PendingLoadJavaPlugin plugin`
- `PluginBase plugin`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginClassLoader pluginClassLoader`
- `PluginClassLoader pluginClassLoader`
- `PluginClassLoader pluginClassLoader`
- `PluginClassLoader pluginClassLoader`
- `PluginClassLoader pluginClassLoader`
- `PluginClassLoader pluginClassLoader`
- `PluginListPageManager pluginListPageManager`  
  _public_
- `PluginManager pluginManager`  
  _final_
- `PluginManifest pluginManifest1`
- `return pluginManifest1`
- `PluginBase> plugins`
- `URI pluginUri`
- `CompletableFuture<Void> preload`
- `ObjectArrayList<CompletableFuture<Void>> preLoadFutures`
- `boolean prev`
- `RawJsonReader rawJsonReader`
- `RawJsonReader rawJsonReader`
- `RawJsonReader rawJsonReader`
- `RawJsonReader rawJsonReader`
- `RawJsonReader rawJsonReader`
- `RawJsonReader rawJsonReader`
- `InputStreamReader reader`
- `InputStreamReader reader`
- `InputStreamReader reader`
- `InputStreamReader reader`
- `InputStreamReader reader`
- `InputStreamReader reader`
- `SemverRange requiredVersion`
- `URL resource`
- `URL resource`
- `return resource`
- `URL resource`
- `return resource`
- `URL resource`
- `return resource`
- `URL resource`
- `return resource`
- `URL resource`
- `URL resource`
- `URL resource`
- `URL resource`
- `boolean result`
- `return result`
- `boolean result`
- `return result`
- `Boolean result`
- `boolean result`
- `return result`
- `ObjectArrayList<URL> results`
- `ObjectArrayList<URL> results`
- `StringBuilder sb`
- `Path self`
- `Semver serverVersion`
- `SemverRange serverVersionRange`
- `PluginListPageManager.SessionSettings> sessionSettingsComponentType`
- `PluginState state`  
  _private_
- `DirectoryStream<Path> stream`
- `InputStream stream`
- `InputStream stream`
- `InputStream stream`
- `InputStream stream`
- `InputStream stream`
- `DirectoryStream<Path> stream`
- `DirectoryStream<Path> stream`
- `InputStream stream`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `URI uri`
- `URI uri`
- `URL url`
- `URL url`
- `URLClassLoader urlClassLoader`

#### Methods / Constructors

- **ctor** `add(future)`
- **ctor** `add(resource)`
- **ctor** `add(resource)`
- **ctor** `add(resource)`
- **ctor** `add(resource)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `calculateLoadOrder(pending)`
- **method** `boolean canLoadOnBoot(@Nonnull PluginManifest manifest)`  
  _private_
- **ctor** `catch(URISyntaxException e)`
- **ctor** `catch(MissingPluginDependencyException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(URISyntaxException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(IOException|URISyntaxException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(ClassNotFoundException classNotFoundException)`
- **method** `new ClassNotFoundException()`
- **method** `new ClassNotFoundException()`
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
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `decodeJson(rawJsonReader, extraInfo)`
- **ctor** `decodeJson(rawJsonReader, extraInfo)`
- **ctor** `decodeJson(rawJsonReader, extraInfo)`
- **ctor** `decodeJson(rawJsonReader, extraInfo)`
- **ctor** `decodeJson(rawJsonReader, extraInfo)`
- **ctor** `decodeJson(rawJsonReader, extraInfo)`
- **method** `boolean dependenciesMatchState(PluginBase plugin, PluginState requiredState, PluginState stage)`  
  _private_
- **ctor** `doneSetup(plugin)`
- **ctor** `doneStart(plugin)`
- **ctor** `doneStop(plugin)`
- **ctor** `doneStop(plugin)`
- **ctor** `findAndLoadPlugin(identifier)`
- **method** `boolean findAndLoadPlugin(PluginIdentifier identifier)`  
  _private_
- **ctor** `findPluginInDirectory(identifier, MODS_PATH)`
- **ctor** `findPluginInDirectory(identifier, modsPath)`
- **method** `Boolean findPluginInDirectory(@Nonnull PluginIdentifier identifier, @Nonnull Path modsPath)`  
  _private_
- **ctor** `findResource("manifest.json")`
- **ctor** `findResource(name)`
- **ctor** `for(int i = 0; i < this.corePlugins.size()`
- **ctor** `for(PendingLoadPlugin pendingLoadPlugin : this.loadOrder)`
- **ctor** `for(PendingLoadPlugin pendingPlugin : this.loadOrder)`
- **ctor** `for(PendingLoadPlugin pendingPlugin : this.loadOrder)`
- **ctor** `for(Path file : stream)`
- **ctor** `for(URL manifestUrl : manifestUrls)`
- **ctor** `for(PluginManifest manifest : manifests)`
- **ctor** `for(PendingLoadPlugin plugin : this.corePlugins)`
- **ctor** `for(URL manifestUrl : manifestUrls)`
- **ctor** `for(arrayOfPluginManifest1 = manifests, i = arrayOfPluginManifest1.length, b = 0; b < i;)`
- **ctor** `for(PluginIdentifier dependencyOnManifest : dependenciesOnManifest)`
- **ctor** `forEach(key -> { /* */ pending.remove(key)`
- **ctor** `forEnclosingClass()`
- **method** `PluginManager get()`  
  _static_
- **ctor** `get(identifier)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(identifier)`
- **ctor** `get(identifier)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(pluginUri)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(uri)`
- **ctor** `get(identifier)`
- **ctor** `get(identifier)`
- **ctor** `get(identifier)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(dependencyOnManifest)`
- **ctor** `get(pluginIdentifier)`
- **ctor** `get(pluginIdentifier)`
- **ctor** `get(pluginIdentifier)`
- **ctor** `get(pluginIdentifier)`
- **method** `PluginManifest> getAvailablePlugins()`
- **method** `PluginBridgeClassLoader getBridgeClassLoader()`  
  _public_
- **ctor** `getClassLoader()`
- **ctor** `getClassLoader()`
- **ctor** `getClassLoader()`
- **ctor** `getClassLoader()`
- **ctor** `getFile()`
- **ctor** `getInputStream()`
- **ctor** `getJarFileURL()`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getManifest()`
- **ctor** `getManifest()`
- **method** `PluginBase getPlugin(PluginIdentifier identifier)`  
  _public_
- **ctor** `getPlugin(identifier)`
- **method** `List<PluginBase> getPlugins()`  
  _public_
- **ctor** `getRequiredVersion()`
- **ctor** `getResource("manifests.json")`
- **ctor** `getResource("manifests.json")`
- **method** `URL getResource0(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader)`  
  _public_
- **method** `URL getResource0(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader, @Nonnull PluginManifest manifest)`  
  _public_
- **method** `Enumeration<URL> getResources0(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader)`  
  _public_
- **method** `Enumeration<URL> getResources0(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader, @Nonnull PluginManifest manifest)`  
  _public_
- **ctor** `getServerVersion()`
- **method** `PluginListPageManager.SessionSettings> getSessionSettingsComponentType()`
- **method** `PluginState getState()`  
  _public_
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getVersion()`
- **ctor** `hasNext()`
- **method** `boolean hasPlugin(PluginIdentifier identifier, @Nonnull SemverRange range)`  
  _public_
- **ctor** `if(plugin != null)`
- **ctor** `if(future != null)`
- **ctor** `if(pending != null)`
- **ctor** `if(pendingDependency != null)`
- **ctor** `if(dependency == null)`
- **ctor** `if(loadedBase != null)`
- **ctor** `if(dependency == null)`
- **ctor** `if(create)`
- **ctor** `if(plugin != null)`
- **ctor** `if(resource == null)`
- **ctor** `if(connection instanceof JarURLConnection)`
- **ctor** `if(plugin instanceof JavaPlugin)`
- **ctor** `if(classLoader != null)`
- **ctor** `if(plugin != null)`
- **ctor** `if(manifestsUrl != null)`
- **ctor** `if(plugin != null)`
- **ctor** `if(preload == null)`
- **ctor** `if(classLoader != pluginClassLoader)`
- **ctor** `if(pluginBase instanceof JavaPlugin)`
- **ctor** `if(classLoader != pluginClassLoader)`
- **method** `new IllegalArgumentException("Tried to load duplicate plugin")`
- **ctor** `initPendingStores()`
- **method** `new InputStreamReader(stream, StandardCharsets.UTF_8)`
- **method** `new InputStreamReader(stream, StandardCharsets.UTF_8)`
- **method** `new InputStreamReader(stream, StandardCharsets.UTF_8)`
- **method** `new InputStreamReader(stream, StandardCharsets.UTF_8)`
- **method** `new InputStreamReader(stream, StandardCharsets.UTF_8)`
- **method** `new InputStreamReader(stream, StandardCharsets.UTF_8)`
- **ctor** `isDisabledByDefault()`
- **ctor** `iterator()`
- **ctor** `join()`
- **ctor** `keySet()`
- **ctor** `load()`
- **method** `boolean load(@Nonnull PluginIdentifier identifier)`  
  _public_
- **method** `return load(plugin)`
- **method** `boolean load(@Nullable PendingLoadPlugin pendingLoadPlugin)`  
  _private_
- **ctor** `load()`
- **method** `Class<?> loadClass(@Nonnull String name, boolean resolve)`  
  _protected_
- **method** `return loadClass0(name, null)`
- **method** `Class<?> loadClass0(@Nonnull String name, PluginClassLoader pluginClassLoader)`  
  _public_
- **method** `Class<?> loadClass0(@Nonnull String name, PluginClassLoader pluginClassLoader, @Nonnull PluginManifest manifest)`  
  _public_
- **ctor** `loadLocalClass(name)`
- **ctor** `loadManifest(file)`
- **ctor** `loadManifest(file)`
- **method** `PluginManifest loadManifest(@Nonnull Path file)`  
  _static_
- **ctor** `loadPendingJavaPlugin(file)`
- **method** `PendingLoadJavaPlugin loadPendingJavaPlugin(@Nonnull Path file)`  
  _private_
- **ctor** `loadPendingJavaPlugin(file)`
- **ctor** `loadPendingJavaPlugin(file)`
- **ctor** `loadPendingPlugin(pending, plugin)`
- **method** `void loadPendingPlugin(@Nonnull Map<PluginIdentifier, PendingLoadPlugin> pending, @Nonnull PendingLoadPlugin plugin)`  
  _static_
- **ctor** `loadPendingPlugin(pending, subPlugin)`
- **ctor** `loadPluginsFromDirectory(pending, modsPath, false, this.availablePlugins)`
- **method** `void loadPluginsFromDirectory(@Nonnull Map<PluginIdentifier, PendingLoadPlugin> pending, @Nonnull Path path, boolean create, @Nonnull Map<PluginIdentifier, PluginManifest> bootRejectMap)`  
  _private_
- **ctor** `loadPluginsInClasspath(pending, this.availablePlugins)`
- **method** `void loadPluginsInClasspath(@Nonnull Map<PluginIdentifier, PendingLoadPlugin> pending, @Nonnull Map<PluginIdentifier, PluginManifest> rejectedBootList)`  
  _private_
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `log("Loading pending core plugins!")`
- **ctor** `log("Skipping loading of %s because it is already loaded!", key)`
- **ctor** `log("Loading plugins!")`
- **ctor** `log(msg)`
- **ctor** `log("Saving plugins config...")`
- **ctor** `log("Failed to create directory: %s", path)`
- **ctor** `log("Failed to find pending plugins from: %s", path)`
- **ctor** `log("Loading pending classpath plugins!")`
- **ctor** `log("Failed to get jar path!")`
- **ctor** `log("Failed to find plugins!")`
- **ctor** `log("Failed to load pending classpath plugin. Failed to load manifest file!")`
- **ctor** `log("Failed to find plugins in %s!", modsPath)`
- **ctor** `log("Failed to load manifest %s.", file)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `newDirectoryStream(path)`
- **ctor** `newDirectoryStream(path)`
- **ctor** `newDirectoryStream(modsPath)`
- **ctor** `next()`
- **ctor** `notifyPluginChange(this.plugins, identifier)`
- **ctor** `notifyPluginChange(this.plugins, identifier)`
- **ctor** `notifyPluginChange(this.plugins, identifier)`
- **ctor** `notifyPluginChange(this.plugins, identifier)`
- **ctor** `notifyPluginChange(this.plugins, identifier)`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `of("mods", new String[0])`
- **ctor** `openConnection()`
- **ctor** `openStream()`
- **ctor** `openStream()`
- **ctor** `openStream()`
- **ctor** `openStream()`
- **ctor** `openStream()`
- **method** `new PendingLoadJavaPlugin(file, manifest, pluginClassLoader)`
- **method** `new PendingLoadJavaPlugin(path, manifest, pluginClassLoader)`
- **method** `new PendingLoadJavaPlugin(path, manifest, pluginClassLoader)`
- **method** `new PendingLoadJavaPlugin(path, manifest, pluginClassLoader)`
- **method** `public PluginBridgeClassLoader(PluginManager pluginManager, ClassLoader parent)`
- **method** `new PluginClassLoader(this, true, new URL[0])`
- **method** `new PluginIdentifier(manifest)`
- **method** `new PluginListPageManager()`
- **method** `public PluginManager()`
- **ctor** `preLoad()`
- **ctor** `preLoad()`
- **method** `new RawJsonReader(reader, buffer)`
- **method** `new RawJsonReader(reader, buffer)`
- **method** `new RawJsonReader(reader, buffer)`
- **method** `new RawJsonReader(reader, buffer)`
- **method** `new RawJsonReader(reader, buffer)`
- **method** `new RawJsonReader(reader, buffer)`
- **method** `new ReentrantReadWriteLock()`
- **ctor** `registerAsParallelCapable()`
- **ctor** `registerComponent(PluginListPageManager.SessionSettings.class, SessionSettings::new)`
- **method** `void registerCorePlugin(@Nonnull PluginManifest builder)`  
  _public_
- **method** `boolean reload(@Nonnull PluginIdentifier identifier)`  
  _public_
- **ctor** `remove()`
- **ctor** `remove(identifier)`
- **ctor** `remove(path)`
- **ctor** `resolve(".")`
- **ctor** `resolve("builtin")`
- **method** `new RuntimeException(e)`
- **method** `void setup()`  
  _public_
- **method** `boolean setup(@Nonnull PluginBase plugin)`  
  _private_
- **ctor** `setup0()`
- **method** `void shutdown()`  
  _public_
- **ctor** `shutdown0(true)`
- **ctor** `shutdown0(false)`
- **ctor** `shutdown0(false)`
- **ctor** `shutdown0(false)`
- **ctor** `shutdown0(false)`
- **ctor** `shutdown0(false)`
- **method** `void start()`  
  _public_
- **ctor** `start(plugin)`
- **method** `boolean start(@Nonnull PluginBase plugin)`  
  _private_
- **ctor** `start0()`
- **method** `new StringBuilder()`
- **ctor** `super(parent)`
- **ctor** `thenAccept(v -> { /* */ setup(plugin)`
- **ctor** `toURI()`
- **ctor** `toURI()`
- **ctor** `toURL()`
- **ctor** `toURL()`
- **ctor** `toURL()`
- **ctor** `tryGetClass(name, pluginClassLoader, pluginBase)`
- **ctor** `tryGetClass(name, pluginClassLoader, pluginBase)`
- **ctor** `tryGetClass(name, pluginClassLoader, pluginBase)`
- **ctor** `tryGetClass(name, pluginClassLoader, pluginBase)`
- **method** `Class<?> tryGetClass(@Nonnull String name, PluginClassLoader pluginClassLoader, PluginBase pluginBase)`  
  _static_
- **ctor** `tryGetResource(name, pluginClassLoader, pluginBase)`
- **ctor** `tryGetResource(name, pluginClassLoader, pluginBase)`
- **method** `URL tryGetResource(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader, @Nullable PluginBase pluginBase)`  
  _static_
- **method** `boolean unload(@Nonnull PluginIdentifier identifier)`  
  _public_
- **ctor** `unloadJavaPlugin(javaPlugin)`
- **method** `void unloadJavaPlugin(JavaPlugin plugin)`  
  _protected_
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `validatePluginDeps(pendingLoadPlugin, pending)`
- **method** `void validatePluginDeps(@Nonnull PendingLoadPlugin pendingLoadPlugin, @Nullable Map<PluginIdentifier, PendingLoadPlugin> pending)`  
  _private_
- **ctor** `validatePluginDeps(pendingLoadPlugin, null)`
- **ctor** `valueOf(sb)`
- **ctor** `valueOf(false)`

### class `PluginBridgeClassLoader`

```java
static class PluginBridgeClassLoader extends ClassLoader
```

#### Fields

- `PluginClassLoader classLoader`
- `PluginClassLoader classLoader`
- `JavaPlugin javaPlugin`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginBase pluginBase`
- `PluginManager pluginManager`  
  _final_
- `URL resource`
- `return resource`
- `URL resource`
- `return resource`
- `URL resource`
- `return resource`
- `URL resource`
- `return resource`
- `URL resource`
- `URL resource`
- `URL resource`
- `URL resource`
- `ObjectArrayList<URL> results`
- `ObjectArrayList<URL> results`

#### Methods / Constructors

- **ctor** `add(resource)`
- **ctor** `add(resource)`
- **ctor** `add(resource)`
- **ctor** `add(resource)`
- **ctor** `catch(ClassNotFoundException classNotFoundException)`
- **method** `new ClassNotFoundException()`
- **method** `new ClassNotFoundException()`
- **ctor** `findResource(name)`
- **ctor** `get(pluginIdentifier)`
- **ctor** `get(pluginIdentifier)`
- **ctor** `get(pluginIdentifier)`
- **ctor** `get(pluginIdentifier)`
- **ctor** `getClassLoader()`
- **ctor** `getClassLoader()`
- **method** `URL getResource0(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader)`  
  _public_
- **method** `URL getResource0(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader, @Nonnull PluginManifest manifest)`  
  _public_
- **method** `Enumeration<URL> getResources0(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader)`  
  _public_
- **method** `Enumeration<URL> getResources0(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader, @Nonnull PluginManifest manifest)`  
  _public_
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `if(classLoader != pluginClassLoader)`
- **ctor** `if(pluginBase instanceof JavaPlugin)`
- **ctor** `if(classLoader != pluginClassLoader)`
- **method** `Class<?> loadClass(@Nonnull String name, boolean resolve)`  
  _protected_
- **method** `return loadClass0(name, null)`
- **method** `Class<?> loadClass0(@Nonnull String name, PluginClassLoader pluginClassLoader)`  
  _public_
- **method** `Class<?> loadClass0(@Nonnull String name, PluginClassLoader pluginClassLoader, @Nonnull PluginManifest manifest)`  
  _public_
- **ctor** `loadLocalClass(name)`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `public PluginBridgeClassLoader(PluginManager pluginManager, ClassLoader parent)`
- **ctor** `registerAsParallelCapable()`
- **ctor** `super(parent)`
- **ctor** `tryGetClass(name, pluginClassLoader, pluginBase)`
- **ctor** `tryGetClass(name, pluginClassLoader, pluginBase)`
- **ctor** `tryGetClass(name, pluginClassLoader, pluginBase)`
- **ctor** `tryGetClass(name, pluginClassLoader, pluginBase)`
- **method** `Class<?> tryGetClass(@Nonnull String name, PluginClassLoader pluginClassLoader, PluginBase pluginBase)`  
  _static_
- **ctor** `tryGetResource(name, pluginClassLoader, pluginBase)`
- **ctor** `tryGetResource(name, pluginClassLoader, pluginBase)`
- **method** `URL tryGetResource(@Nonnull String name, @Nullable PluginClassLoader pluginClassLoader, @Nullable PluginBase pluginBase)`  
  _static_
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`

