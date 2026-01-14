# server/core/modules/singleplayer/SingleplayerModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/singleplayer/SingleplayerModule.java`

## Types

### class `SingleplayerModule`

```java
public class SingleplayerModule extends JavaPlugin
```

#### Fields

- `Access access`  
  _private_
- `InetSocketAddress boundAddress`
- `SingleplayerRequestAccessEvent> dispatchFor`
- `short externalPort`
- `InetSocketAddress inetSocketAddress`
- `SingleplayerModule instance`  
  _static_
- `return instance`
- `PluginManifest MANIFEST`  
  _final_
- `Integer pid`
- `List<InetSocketAddress> publicAddresses`  
  _private_
- `Access requestedAccess`  
  _private_
- `ServerManager serverManager`
- `SocketAddress socketAddress`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `checkClientPid()`
- **method** `void checkClientPid()`  
  _static_
- **ctor** `dispatchFor(SingleplayerRequestAccessEvent.class)`
- **method** `SingleplayerModule get()`  
  _static_
- **ctor** `get()`
- **method** `Access getAccess()`  
  _public_
- **ctor** `getNonLoopbackAddress()`
- **ctor** `getPort()`
- **method** `Access getRequestedAccess()`  
  _public_
- **method** `String getUsername()`  
  _static_
- **method** `UUID getUuid()`  
  _static_
- **ctor** `if(Constants.SINGLEPLAYER)`
- **ctor** `if(pid != null)`
- **ctor** `if(access != Access.Private)`
- **ctor** `if(boundAddress != null)`
- **ctor** `if(socketAddress instanceof InetSocketAddress)`
- **ctor** `if(this.requestedAccess != access)`
- **method** `new IllegalArgumentException("Server access can only be modified in singleplayer!")`
- **method** `boolean isOwner(@Nonnull PlayerRef player)`  
  _static_
- **method** `boolean isOwner(PlayerAuthentication playerAuth, @Nonnull UUID playerUuid)`  
  _static_
- **ctor** `localAddress()`
- **ctor** `log("Client PID: %d", pid)`
- **ctor** `log("Failed to check client PID!")`
- **ctor** `log("Failed to get bound port")`
- **method** `void requestServerAccess(Access access)`  
  _public_
- **ctor** `requestServerAccess(Access.Private)`
- **method** `void setPublicAddresses(List<InetSocketAddress> publicAddresses)`  
  _public_
- **method** `void setup()`  
  _protected_
- **ctor** `shutdownServer(ShutdownReason.CLIENT_GONE)`
- **method** `public SingleplayerModule(@Nonnull JavaPluginInit init)`
- **method** `void start()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `unbind(channel)`
- **method** `void updateAccess(@Nonnull Access access)`  
  _public_
- **ctor** `valueOf(Options.CLIENT_PID)`
- **ctor** `valueOf(Options.OWNER_UUID)`
- **ctor** `valueOf(Options.OWNER_NAME)`

