# server/core/io/ServerManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/ServerManager.java`

## Types

### class `ServerManager`

```java
public class ServerManager extends JavaPlugin
```

#### Fields

- `InetAddress address`
- `InetAddress address`
- `InetAddress address`
- `InetAddress anyNonLoopbackAddress`
- `InetAddress anyNonLoopbackAddress`
- `InetAddress anyPublicAddress`
- `CompletableFuture<Void> bootFuture`  
  _private_
- `Channel channel`
- `Channel channel`
- `return channel`
- `Channel channelIpv4`
- `Channel channelIpv6`
- `Channel channelIpv6Localhost`
- `ChannelFuture f`
- `return false`
- `CompletableFuture<Void> future`
- `InetSocketAddress inetSocketAddress`
- `return inetSocketAddress`
- `return inetSocketAddress`
- `InetSocketAddress inetSocketAddress`
- `return inetSocketAddress`
- `InetSocketAddress inetSocketAddress`
- `return inetSocketAddress`
- `ServerManager instance`  
  _static_
- `return instance`
- `List<Channel> listeners`  
  _final_
- `InetAddress[] localhosts`
- `PluginManifest MANIFEST`  
  _final_
- `NetworkUtil.AddressType[] NON_PUBLIC_ADDRESS_TYPES`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `CompletableFuture<Void> registerFuture`  
  _private_
- `CompletableFuture<Void> registerFuture`
- `SocketAddress socketAddress`
- `SocketAddress socketAddress`
- `SocketAddress socketAddress`
- `long start`
- `long start`
- `long start`
- `SubPacketHandler>> subPacketHandlers`
- `boolean success`
- `return success`
- `Transport transport`  
  _private_
- `return true`

#### Methods / Constructors

- **ctor** `add(channelIpv6)`
- **ctor** `add(channelIpv4)`
- **ctor** `add(channelIpv6Localhost)`
- **ctor** `add(channel)`
- **ctor** `add(supplier)`
- **ctor** `await(1L, TimeUnit.SECONDS)`
- **ctor** `bind(address)`
- **method** `boolean bind(@Nonnull InetSocketAddress address)`  
  _public_
- **ctor** `bind0(address)`
- **method** `Channel bind0(@Nonnull InetSocketAddress address)`  
  _private_
- **ctor** `build()`
- **ctor** `catch(UnknownHostException e)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `channel()`
- **ctor** `clear()`
- **ctor** `disconnectAllPLayers()`
- **ctor** `for(Channel channel : this.listeners)`
- **ctor** `for(Channel channel : this.listeners)`
- **ctor** `for(Channel channel : this.listeners)`
- **ctor** `for(Channel channel : this.listeners)`
- **ctor** `for(Function<IPacketHandler, SubPacketHandler> subPacketHandler : this.subPacketHandlers)`
- **method** `ServerManager get()`  
  _static_
- **ctor** `getAddress()`
- **ctor** `getAddress()`
- **ctor** `getAddress()`
- **ctor** `getAllByName("localhost")`
- **ctor** `getFirstAddressWithout(NON_PUBLIC_ADDRESS_TYPES)`
- **ctor** `getFirstNonLoopbackAddress()`
- **ctor** `getFirstNonLoopbackAddress()`
- **method** `List<Channel> getListeners()`  
  _public_
- **method** `InetSocketAddress getLocalOrPublicAddress()`  
  _public_
- **method** `InetSocketAddress getNonLoopbackAddress()`  
  _public_
- **ctor** `getNow(null)`
- **ctor** `getNow(null)`
- **method** `InetSocketAddress getPublicAddress()`  
  _public_
- **ctor** `if(registerFuture != null)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **ctor** `if(socketAddress instanceof InetSocketAddress)`
- **ctor** `if(socketAddress instanceof InetSocketAddress)`
- **ctor** `if(socketAddress instanceof InetSocketAddress)`
- **method** `new IllegalArgumentException("Listeners is empty after starting ServerManager!!")`
- **ctor** `init()`
- **method** `void init()`  
  _public_
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `localAddress()`
- **ctor** `localAddress()`
- **ctor** `localAddress()`
- **ctor** `log("Finished shutting down ServerManager...")`
- **ctor** `log("Could not bind to host %s", address)`
- **ctor** `log("Failed to bind to %s", address)`
- **ctor** `log("Closing listener %s", channel)`
- **ctor** `log("Failed to await for listener to close!")`
- **method** `new MatchException(null, null)`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **method** `new ObjectArrayList()`
- **method** `void populateSubPacketHandlers(@Nonnull GamePacketHandler packetHandler)`  
  _public_
- **method** `new QUICTransport()`
- **ctor** `registerSubPacketHandlers(com.hypixel.hytale.server.core.io.handlers.game.InventoryPacketHandler::new)`
- **method** `void registerSubPacketHandlers(@Nonnull Function<IPacketHandler, SubPacketHandler> supplier)`  
  _public_
- **ctor** `remove(channel)`
- **ctor** `return(channelIpv4 != null || channelIpv6 != null)`
- **ctor** `return(channel != null)`
- **method** `public ServerManager(@Nonnull JavaPluginInit init)`
- **method** `void setup()`  
  _protected_
- **method** `void shutdown()`  
  _protected_
- **ctor** `shutdown()`
- **ctor** `sneakyThrow(e)`
- **method** `void start()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `sync()`
- **method** `boolean unbind(@Nonnull Channel channel)`  
  _public_
- **ctor** `unbind0(channel)`
- **ctor** `unbind0(channel)`
- **method** `boolean unbind0(@Nonnull Channel channel)`  
  _private_
- **ctor** `unbindAllListeners()`
- **method** `void unbindAllListeners()`  
  _public_
- **ctor** `unmodifiableList(this.listeners)`
- **method** `void waitForBindComplete()`  
  _public_

