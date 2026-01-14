# plugin/early/TransformingClassLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/plugin/early/TransformingClassLoader.java`

## Types

### class `TransformingClassLoader`

```java
final class TransformingClassLoader extends URLClassLoader /* */
```

#### Fields

- `ClassLoader appClassLoader`  
  _final_
- `int bangIndex`
- `String classPath`
- `Class<?> clazz`
- `return clazz`
- `Class<?> clazz`
- `Class<?> clazz1`
- `return clazz1`
- `CodeSource codeSource`
- `URL codeSourceUrl`
- `return false`
- `String internalName`
- `InputStream is`
- `Class<?> loaded`
- `return loaded`
- `ProtectionDomain protectionDomain`
- `URL resource`
- `return resource`
- `return resource`
- `return resource`
- `Set<String> SECURE_PACKAGE_PREFIXES`  
  _final_
- `throw throwable`
- `byte[] transformed`
- `List<ClassTransformer> transformers`  
  _final_
- `return true`
- `String urlStr`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(IOException iOException)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `close()`
- **ctor** `close()`
- **method** `return defineClass(name, classBytes, 0, classBytes.length, protectionDomain)`
- **ctor** `findLoadedClass(name)`
- **ctor** `findResource(internalName + ".class")`
- **ctor** `for(ClassTransformer transformer : this.transformers)`
- **ctor** `for(String prefix : SECURE_PACKAGE_PREFIXES)`
- **ctor** `getCodeSourceUrl(resource, internalName)`
- **method** `URL getCodeSourceUrl(URL resource, String internalName)`  
  _static_
- **ctor** `if(loaded != null)`
- **ctor** `if(resource != null)`
- **ctor** `if(transformed != null)`
- **ctor** `if(bangIndex > 0)`
- **ctor** `indexOf("!/")`
- **method** `boolean isPreloadedClass(@Nonnull String name)`  
  _static_
- **method** `boolean isSecureClass(@Nonnull String name)`  
  _static_
- **method** `Class<?> loadClass(String name, boolean resolve)`  
  _protected_
- **ctor** `loadClass(name)`
- **ctor** `loadClass(name, resolve)`
- **ctor** `openStream()`
- **ctor** `printStackTrace()`
- **method** `new ProtectionDomain(codeSource, null, this, null)`
- **ctor** `replace('.', '/')`
- **ctor** `resolveClass(loaded)`
- **ctor** `resolveClass(clazz)`
- **ctor** `resolveClass(clazz)`
- **ctor** `super(urls, parent)`
- **ctor** `toString()`
- **ctor** `transform(name, internalName, classBytes)`
- **method** `Class<?> transformAndDefine(String name, String internalName, byte[] classBytes, URL resource)`  
  _private_
- **method** `public TransformingClassLoader(@Nonnull URL[] urls, @Nonnull List<ClassTransformer> transformers, ClassLoader parent, ClassLoader appClassLoader)`

