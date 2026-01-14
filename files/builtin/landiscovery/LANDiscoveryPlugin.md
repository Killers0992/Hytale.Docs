# builtin/landiscovery/LANDiscoveryPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/landiscovery/LANDiscoveryPlugin.java`

## Types

### class `LANDiscoveryPlugin`

```java
public class LANDiscoveryPlugin extends JavaPlugin
```

#### Fields

- `LANDiscoveryPlugin instance`  
  _static_
- `return instance`
- `LANDiscoveryThread lanDiscoveryThread`  
  _private_

#### Methods / Constructors

- **ctor** `close()`
- **method** `LANDiscoveryPlugin get()`  
  _static_
- **method** `LANDiscoveryThread getLanDiscoveryThread()`  
  _public_
- **ctor** `if(!enabled && this.lanDiscoveryThread != null)`
- **method** `else if(enabled && this.lanDiscoveryThread == null)`
- **method** `new IllegalArgumentException("Listener thread already exists!")`
- **ctor** `interrupt()`
- **method** `boolean isLANDiscoveryEnabled()`  
  _public_
- **method** `public LANDiscoveryPlugin(@Nonnull JavaPluginInit init)`
- **method** `new LANDiscoveryThread()`
- **ctor** `return(this.lanDiscoveryThread != null)`
- **ctor** `setLANDiscoveryEnabled(false)`
- **method** `void setLANDiscoveryEnabled(boolean enabled)`  
  _public_
- **method** `void setup()`  
  _protected_
- **method** `void shutdown()`  
  _protected_
- **method** `void start()`  
  _protected_
- **ctor** `start()`
- **ctor** `super(init)`

