# Main.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/Main.java`

## Types

### class `Main`

```java
final class Main
```

#### Fields

- `ClassLoader appClassLoader`
- `Throwable cause`
- `ClassLoader classLoader`
- `String classpath`
- `Error err`
- `throw err`
- `Class<?> lateMainClass`
- `Method mainMethod`
- `Path path`
- `RuntimeException re`
- `throw re`
- `TransformingClassLoader transformingClassLoader`
- `URLClassLoader urlClassLoader`
- `URL[] urls`
- `ObjectArrayList<URL> urls`

#### Methods / Constructors

- **ctor** `catch(ClassNotFoundException|NoSuchMethodException|IllegalAccessException e)`
- **ctor** `catch(InvocationTargetException e)`
- **ctor** `catch(Exception e)`
- **ctor** `getCause()`
- **ctor** `getClassLoader()`
- **ctor** `getClassLoader()`
- **ctor** `getClasspathUrls()`
- **method** `URL[] getClasspathUrls()`  
  _static_
- **ctor** `getMethod("lateMain", new Class[] { String[].class })`
- **ctor** `getProperty("java.class.path")`
- **ctor** `getURLs()`
- **ctor** `if(cause instanceof RuntimeException)`
- **ctor** `if(cause instanceof Error)`
- **ctor** `if(classLoader instanceof URLClassLoader)`
- **ctor** `invoke(null, new Object[] { args })`
- **ctor** `lateMain(args)`
- **ctor** `launchWithTransformingClassLoader(args)`
- **method** `void launchWithTransformingClassLoader(@Nonnull String[] args)`  
  _static_
- **ctor** `loadClass("com.hypixel.hytale.LateMain")`
- **ctor** `loadEarlyPlugins(args)`
- **method** `void main(String[] args)`  
  _static_
- **method** `new ObjectArrayList()`
- **ctor** `of(pathStr, new String[0])`
- **ctor** `println("[EarlyPlugin] Failed to parse classpath entry: " + pathStr)`
- **method** `new RuntimeException("Failed to launch with transforming classloader", e)`
- **ctor** `setDefault(Locale.ENGLISH)`
- **ctor** `setProperty("java.awt.headless", "true")`
- **ctor** `setProperty("file.encoding", "UTF-8")`
- **ctor** `toArray(x$0 -> new URL[x$0])`

