# server/core/HytaleServerConfig$ModConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/HytaleServerConfig$ModConfig.java`

## Types

### class `ModConfig`

```java
public class ModConfig
```

#### Fields

- `BuilderCodec<ModConfig> CODEC`  
  _final_
- `Boolean enabled`  
  _private_
- `SemverRange requiredVersion`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Boolean getEnabled()`  
  _public_
- **method** `SemverRange getRequiredVersion()`  
  _public_
- **method** `void setBoot(HytaleServerConfig serverConfig, PluginIdentifier identifier, boolean enabled)`  
  _static_
- **method** `void setEnabled(Boolean enabled)`  
  _public_
- **method** `void setRequiredVersion(SemverRange requiredVersion)`  
  _public_
- **ctor** `valueOf(enabled)`

