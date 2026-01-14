# server/core/plugin/pending/PendingLoadJavaPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/pending/PendingLoadJavaPlugin.java`

## Types

### class `PendingLoadJavaPlugin`

```java
public class PendingLoadJavaPlugin extends PendingLoadPlugin
```

#### Fields

- `Constructor<?> constructor`
- `Path dataDirectory`
- `JavaPluginInit init`
- `HytaleLogger LOGGER`  
  _final_
- `Class<?> mainClass`
- `PluginManifest manifest`
- `return null`
- `PluginClassLoader urlClassLoader`  
  _final_

#### Methods / Constructors

- **ctor** `catch(ClassNotFoundException e)`
- **ctor** `catch(NoSuchMethodException e)`
- **ctor** `catch(Throwable e)`
- **method** `PendingLoadPlugin createSubPendingLoadPlugin(@Nonnull PluginManifest manifest)`  
  _public_
- **ctor** `forEnclosingClass()`
- **ctor** `getConstructor(new Class[] { JavaPluginInit.class })`
- **ctor** `getManifest()`
- **method** `boolean isInServerClassPath()`  
  _public_
- **ctor** `isInServerClassPath()`
- **method** `JavaPlugin load()`  
  _public_
- **ctor** `newInstance(new Object[] { init })`
- **method** `public PendingLoadJavaPlugin(@Nullable Path path, @Nonnull PluginManifest manifest, @Nonnull PluginClassLoader urlClassLoader)`
- **ctor** `super(path, manifest)`
- **method** `String toString()`  
  _public_

