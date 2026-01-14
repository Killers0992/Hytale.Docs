# common/util/java/ManifestUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/util/java/ManifestUtil.java`

## Types

### class `ManifestUtil`

```java
public class ManifestUtil
```

#### Fields

- `ClassLoader cl`
- `Enumeration<URL> enumeration`
- `CachedSupplier<String> IMPLEMENTATION_PATCHLINE`  
  _final_
- `CachedSupplier<String> IMPLEMENTATION_REVISION_ID`  
  _final_
- `CachedSupplier<String> IMPLEMENTATION_VERSION`  
  _final_
- `InputStream is`
- `Manifest localManifest`
- `Manifest localManifest`
- `Manifest localManifest`
- `Attributes mainAttributes`
- `CachedSupplier<Manifest> MANIFEST`  
  _final_
- `return null`
- `String PATCHLINE_PROPERTY`  
  _final_
- `Manifest possible`
- `String REVISION_ID_PROPERTY`  
  _final_
- `Manifest theManifest`
- `return theManifest`
- `URL url`
- `String value`
- `String VENDOR_ID_PROPERTY`  
  _final_
- `String vendorId`
- `String version`
- `CachedSupplier<Semver> VERSION`  
  _final_
- `String VERSION_PROPERTY`  
  _final_

#### Methods / Constructors

- **ctor** `addSuppressed(x2)`
- **ctor** `catch(Throwable t$)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `fromString(version)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getClassLoader()`
- **method** `String getImplementationRevisionId()`  
  _static_
- **method** `String getImplementationVersion()`  
  _static_
- **ctor** `getMainAttributes()`
- **method** `Manifest getManifest()`  
  _static_
- **method** `String getPatchline()`  
  _static_
- **ctor** `getResources("META-INF/MANIFEST.MF")`
- **ctor** `getValue("Implementation-Vendor-Id")`
- **ctor** `getValue("Implementation-Patchline")`
- **method** `Semver getVersion()`  
  _static_
- **method** `boolean isJar()`  
  _static_
- **ctor** `log("Exception was thrown getting manifest!", t)`
- **ctor** `log("Exception was thrown getting implementation version!", t)`
- **ctor** `log("Exception was thrown getting implementation revision id!", t)`
- **ctor** `log("Exception was thrown getting implementation patchline!", t)`
- **method** `new Manifest(is)`
- **ctor** `nextElement()`
- **ctor** `openStream()`

