# plugin/early/EarlyPluginLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/plugin/early/EarlyPluginLoader.java`

## Types

### class `EarlyPluginLoader`

```java
final class EarlyPluginLoader
```

#### Fields

- `boolean acceptEarlyPlugins`
- `Path EARLY_PLUGINS_PATH`  
  _final_
- `return false`
- `int i`
- `boolean isSingleplayer`
- `ObjectArrayList<Path> paths`
- `URLClassLoader pluginClassLoader`  
  _static_
- `return pluginClassLoader`
- `DirectoryStream<Path> stream`
- `throw throwable`
- `List<ClassTransformer> transformers`  
  _final_
- `return true`
- `ObjectArrayList<URL> urls`
- `String value`

#### Methods / Constructors

- **ctor** `add(transformer)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **method** `void collectPluginJars(Path path, List<URL> urls)`  
  _static_
- **ctor** `exit(1)`
- **ctor** `for(int i = 0; i < args.length; i++)`
- **ctor** `for(String arg : args)`
- **ctor** `for(Path file : stream)`
- **method** `URLClassLoader getPluginClassLoader()`  
  _static_
- **method** `List<ClassTransformer> getTransformers()`  
  _static_
- **ctor** `hasFlag(args, "--singleplayer")`
- **ctor** `hasFlag(args, "--accept-early-plugins")`
- **method** `boolean hasFlag(String[] args, String flag)`  
  _static_
- **method** `boolean hasTransformers()`  
  _static_
- **ctor** `if(!isSingleplayer && !acceptEarlyPlugins)`
- **ctor** `isEmpty()`
- **method** `void loadEarlyPlugins(@Nonnull String[] args)`  
  _static_
- **ctor** `newDirectoryStream(path, "*.jar")`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `of("earlyplugins", new String[0])`
- **method** `List<Path> parseEarlyPluginPaths(@Nonnull String[] args)`  
  _static_
- **ctor** `print("Press ENTER to accept and continue...")`
- **ctor** `println("ERROR: Early plugins require interactive confirmation, but no console is available.")`
- **ctor** `println("Pass --accept-early-plugins to accept the risk and continue.")`
- **ctor** `readLine()`
- **ctor** `unmodifiableList(transformers)`

### class `transformer`

```java
class transformer
```

