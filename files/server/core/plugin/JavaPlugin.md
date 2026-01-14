# server/core/plugin/JavaPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/JavaPlugin.java`

## Types

### class `JavaPlugin`

```java
abstract class JavaPlugin extends PluginBase /* */
```

#### Fields

- `AssetModule assetModule`
- `PluginClassLoader classLoader`  
  _final_
- `AssetPack existing`
- `Path file`  
  _final_
- `String id`

#### Methods / Constructors

- **ctor** `get()`
- **ctor** `getAssetPack(id)`
- **ctor** `getClassLoader()`
- **method** `PluginClassLoader getClassLoader()`  
  _public_
- **ctor** `getFile()`
- **method** `Path getFile()`  
  _public_
- **method** `PluginType getType()`  
  _final_
- **ctor** `if(existing != null)`
- **method** `public JavaPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `log("Asset pack %s already exists, skipping embedded pack", id)`
- **ctor** `setPlugin(this)`
- **method** `void start0()`  
  _protected_
- **ctor** `start0()`
- **ctor** `super(init)`
- **ctor** `toString()`

