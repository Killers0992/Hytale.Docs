# server/core/plugin/PluginClassLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/PluginClassLoader.java`

## Types

### class `PluginClassLoader`

```java
public class PluginClassLoader extends URLClassLoader
```

#### Fields

- `PluginManager.PluginBridgeClassLoader bridge`
- `PluginManager.PluginBridgeClassLoader bridge`
- `Enumeration<URL> bridgeResources`
- `return false`
- `boolean inServerClassPath`  
  _final_
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadClass`
- `return loadClass`
- `Class<?> loadedClass`
- `return loadedClass`
- `ClassLoader parent`
- `JavaPlugin plugin`  
  _private_
- `PluginManager pluginManager`  
  _final_
- `Enumeration<URL> pluginResources`
- `URL resource`
- `return resource`
- `return resource`
- `return resource`
- `ObjectArrayList<URL> results`
- `Enumeration<URL> serverResources`
- `String THIRD_PARTY_LOADER_NAME`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `catch(ClassNotFoundException classNotFoundException)`
- **ctor** `catch(ClassNotFoundException classNotFoundException)`
- **ctor** `catch(ClassNotFoundException classNotFoundException)`
- **ctor** `catch(ClassNotFoundException classNotFoundException)`
- **ctor** `catch(ClassNotFoundException classNotFoundException)`
- **method** `new ClassNotFoundException(name)`
- **ctor** `findLoadedClass(name)`
- **ctor** `getBridgeClassLoader()`
- **ctor** `getBridgeClassLoader()`
- **ctor** `getCause()`
- **ctor** `getParent()`
- **method** `URL getResource(@Nonnull String name)`  
  _public_
- **ctor** `getResource(name)`
- **ctor** `getResource(name)`
- **ctor** `getResource0(name, this)`
- **method** `Enumeration<URL> getResources(@Nonnull String name)`  
  _public_
- **ctor** `getResources(name)`
- **ctor** `getResources(name)`
- **ctor** `getResources0(name, this)`
- **ctor** `if(useBridge)`
- **ctor** `if(this.plugin != null)`
- **ctor** `if(loadedClass == null)`
- **ctor** `if(parent != null)`
- **ctor** `if(loadedClass == null)`
- **ctor** `if(this.plugin != null)`
- **ctor** `if(this.plugin != null)`
- **method** `boolean isFromThirdPartyPlugin(@Nullable Throwable throwable)`  
  _static_
- **method** `boolean isInServerClassPath()`  
  _public_
- **method** `Class<?> loadClass(@Nonnull String name, boolean resolve)`  
  _protected_
- **ctor** `loadClass(name)`
- **ctor** `loadClass(name, false)`
- **ctor** `loadClass(name)`
- **method** `return loadClass0(name, true)`
- **method** `Class<?> loadClass0(@Nonnull String name, boolean useBridge)`  
  _private_
- **ctor** `loadClass0(name, this)`
- **ctor** `loadClass0(name, false)`
- **method** `Class<?> loadLocalClass(@Nonnull String name)`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `public PluginClassLoader(@Nonnull PluginManager pluginManager, boolean inServerClassPath, @Nonnull URL... urls)`
- **ctor** `registerAsParallelCapable()`
- **method** `void setPlugin(@Nonnull JavaPlugin plugin)`
- **ctor** `while(throwable != null)`

