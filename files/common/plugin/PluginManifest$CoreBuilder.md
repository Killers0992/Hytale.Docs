# common/plugin/PluginManifest$CoreBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/plugin/PluginManifest$CoreBuilder.java`

## Types

### class `CoreBuilder`

```java
public class CoreBuilder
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

