# common/plugin/PluginManifest.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/plugin/PluginManifest.java`

## Types

### class `PluginManifest`

```java
public class PluginManifest
```

#### Fields

- `Codec<PluginManifest[]> ARRAY_CODEC`  
  _final_
- `List<AuthorInfo> authors`  
  _private_
- `BuilderCodec.Builder<PluginManifest> BUILDER`  
  _final_
- `Codec<PluginManifest> CODEC`  
  _final_
- `String CORE_GROUP`  
  _final_
- `String CORE_GROUP`  
  _final_
- `Semver CORE_VERSION`  
  _final_
- `Semver CORE_VERSION`  
  _final_
- `SemverRange> dependencies`
- `SemverRange> dependencies`
- `String description`  
  _private_
- `String description`  
  _private_
- `boolean disabledByDefault`  
  _private_
- `String group`  
  _private_
- `String group`  
  _final_
- `boolean includesAssetPack`  
  _private_
- `SemverRange> loadBefore`
- `SemverRange> loadBefore`
- `String main`  
  _private_
- `String main`  
  _final_
- `String name`  
  _private_
- `String name`  
  _final_
- `SemverRange> optionalDependencies`
- `SemverRange> optionalDependencies`
- `SemverRange serverVersion`  
  _private_
- `List<PluginManifest> subPlugins`  
  _private_
- `return this`
- `return this`
- `return this`
- `return this`
- `Semver version`  
  _private_
- `Semver version`  
  _final_
- `String website`  
  _private_

#### Methods / Constructors

- **ctor** `add()`
- **method** `new ArrayCodec(CODEC, x$0 -> new PluginManifest[x$0])`
- **ctor** `build()`
- **method** `PluginManifest build()`  
  _public_
- **ctor** `builder(PluginManifest.class, PluginManifest::new)`
- **method** `private CoreBuilder(@Nonnull String group, @Nonnull String name, @Nonnull Semver version, @Nonnull String main)`
- **method** `CoreBuilder corePlugin(@Nonnull Class<?> pluginClass)`  
  _static_
- **method** `CoreBuilder corePlugin(@Nonnull Class<?> pluginClass)`  
  _static_
- **method** `CoreBuilder depends(@Nonnull Class<?>... dependencies)`  
  _final_
- **method** `CoreBuilder description(@Nonnull String description)`  
  _public_
- **ctor** `for(Class<?> dependency : dependencies)`
- **ctor** `for(Class<?> optionalDependency : dependencies)`
- **ctor** `for(Class<?> plugin : plugins)`
- **method** `List<AuthorInfo> getAuthors()`  
  _public_
- **method** `SemverRange> getDependencies()`
- **method** `String getDescription()`  
  _public_
- **method** `String getGroup()`  
  _public_
- **method** `SemverRange> getLoadBefore()`
- **method** `String getMain()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `SemverRange> getOptionalDependencies()`
- **method** `SemverRange getServerVersion()`  
  _public_
- **method** `List<PluginManifest> getSubPlugins()`  
  _public_
- **ctor** `getVersion()`
- **method** `Semver getVersion()`  
  _public_
- **ctor** `getVersion()`
- **method** `String getWebsite()`  
  _public_
- **method** `boolean includesAssetPack()`  
  _public_
- **method** `void inherit(@Nonnull PluginManifest manifest)`  
  _public_
- **method** `void injectDependency(PluginIdentifier identifier, SemverRange range)`  
  _public_
- **method** `boolean isDisabledByDefault()`  
  _public_
- **method** `CoreBuilder loadsBefore(@Nonnull Class<?>... plugins)`  
  _final_
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `CoreBuilder optDepends(@Nonnull Class<?>... dependencies)`  
  _final_
- **method** `public PluginManifest(@Nonnull String group, @Nonnull String name, @Nonnull Semver version, @Nullable String description, @Nonnull List<AuthorInfo> authors, @Nullable String website, @Nullable String main, @Nullable SemverRange serverVersion, @Nonnull Map<PluginIdentifier, SemverRange> dependencies, @Nonnull Map<PluginIdentifier, SemverRange> optionalDependencies, @Nonnull Map<PluginIdentifier, SemverRange> loadBefore, @Nonnull List<PluginManifest> subPlugins, boolean disabledByDefault)`
- **method** `public PluginManifest()`
- **ctor** `put(identifier, range)`
- **method** `void setAuthors(@Nonnull List<AuthorInfo> authors)`  
  _public_
- **method** `void setDescription(@Nullable String description)`  
  _public_
- **method** `void setGroup(@Nonnull String group)`  
  _public_
- **method** `void setName(@Nonnull String name)`  
  _public_
- **method** `void setVersion(@Nullable Semver version)`  
  _public_
- **method** `void setWebsite(@Nullable String website)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiableList(this.authors)`
- **ctor** `unmodifiableList(this.subPlugins)`
- **ctor** `unmodifiableMap(this.dependencies)`
- **ctor** `unmodifiableMap(this.optionalDependencies)`
- **ctor** `unmodifiableMap(this.loadBefore)`

### class `CoreBuilder`

```java
static class CoreBuilder
```

#### Fields

- `String CORE_GROUP`  
  _final_
- `Semver CORE_VERSION`  
  _final_
- `SemverRange> dependencies`
- `String description`  
  _private_
- `String group`  
  _final_
- `SemverRange> loadBefore`
- `String main`  
  _final_
- `String name`  
  _final_
- `SemverRange> optionalDependencies`
- `return this`
- `return this`
- `return this`
- `return this`
- `Semver version`  
  _final_

#### Methods / Constructors

- **method** `PluginManifest build()`  
  _public_
- **method** `private CoreBuilder(@Nonnull String group, @Nonnull String name, @Nonnull Semver version, @Nonnull String main)`
- **method** `CoreBuilder corePlugin(@Nonnull Class<?> pluginClass)`  
  _static_
- **method** `CoreBuilder depends(@Nonnull Class<?>... dependencies)`  
  _final_
- **method** `CoreBuilder description(@Nonnull String description)`  
  _public_
- **ctor** `for(Class<?> dependency : dependencies)`
- **ctor** `for(Class<?> optionalDependency : dependencies)`
- **ctor** `for(Class<?> plugin : plugins)`
- **ctor** `getVersion()`
- **method** `CoreBuilder loadsBefore(@Nonnull Class<?>... plugins)`  
  _final_
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `CoreBuilder optDepends(@Nonnull Class<?>... dependencies)`  
  _final_

