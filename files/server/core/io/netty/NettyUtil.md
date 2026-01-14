# server/core/io/netty/NettyUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/netty/NettyUtil.java`

## Types

### class `NettyUtil`

```java
public class NettyUtil
```

#### Fields

- `HytaleLogger CONNECTION_EXCEPTION_LOGGER`  
  _final_
- `T> constructor`
- `ThreadFactory factory`
- `return false`
- `return false`
- `return false`
- `SocketProtocolFamily family`  
  _final_
- `String HANDLER`  
  _final_
- `LoggingHandler LOGGER`  
  _final_
- `String LOGGER_KEY`  
  _final_
- `HytaleLoggerBackend loggerBackend`
- `ChannelHandler oldHandler`
- `PacketHandler oldPlayerConnection`
- `String PACKET_ARRAY_ENCODER`  
  _final_
- `PacketArrayEncoder PACKET_ARRAY_ENCODER_INSTANCE`  
  _final_
- `String PACKET_DECODER`  
  _final_
- `String PACKET_ENCODER`  
  _final_
- `HytaleLogger PACKET_LOGGER`  
  _final_
- `QuicChannel quicChannel`
- `QuicChannel quicChannel`
- `QuicChannel quicChannel`
- `QuicStreamChannel quicStreamChannel`
- `QuicStreamChannel quicStreamChannel`
- `QuicStreamChannel quicStreamChannel`
- `String RATE_LIMIT`  
  _final_
- `InetSocketAddress remoteInetSocketAddress1`
- `InetSocketAddress remoteInetSocketAddress2`
- `SocketAddress remoteSocketAddress1`
- `SocketAddress remoteSocketAddress2`
- `String TIMEOUT_HANDLER`  
  _final_
- `return true`
- `return true`
- `Universe universe`

#### Methods / Constructors

- **ctor** `catch(NoSuchMethodException e)`
- **ctor** `catch(Throwable t)`
- **ctor** `checkNotNull(clazz, "clazz")`
- **ctor** `daemonCounted(name + " - %d")`
- **method** `new EpollEventLoopGroup(nThreads, factory)`
- **method** `String formatLocalAddress(Channel channel)`  
  _static_
- **method** `String formatRemoteAddress(Channel channel)`  
  _static_
- **ctor** `get("ConnectionExceptionLogging")`
- **ctor** `get("PacketLogging")`
- **ctor** `get()`
- **ctor** `getConstructor(new Class[] { SocketProtocolFamily.class })`
- **method** `DatagramChannel> getDatagramChannelFactory(SocketProtocolFamily family)`
- **method** `EventLoopGroup getEventLoopGroup(String name)`  
  _static_
- **method** `return getEventLoopGroup(0, name)`
- **method** `EventLoopGroup getEventLoopGroup(int nThreads, String name)`  
  _static_
- **ctor** `getHandler()`
- **method** `SocketAddress getRemoteSocketAddress(Channel channel)`  
  _static_
- **ctor** `getRemoteSocketAddress(channel1)`
- **ctor** `getRemoteSocketAddress(channel2)`
- **method** `ServerChannel> getServerChannel()`
- **method** `String getSimpleName()`  
  _public_
- **ctor** `if(universe != null)`
- **ctor** `if(newLevel == Level.OFF)`
- **ctor** `if(oldHandler instanceof PlayerChannelHandler)`
- **ctor** `if(nThreads == 0)`
- **ctor** `if(channel instanceof QuicChannel)`
- **ctor** `if(channel instanceof QuicStreamChannel)`
- **ctor** `if(channel instanceof QuicChannel)`
- **ctor** `if(channel instanceof QuicStreamChannel)`
- **ctor** `if(channel instanceof QuicChannel)`
- **ctor** `if(channel instanceof QuicStreamChannel)`
- **ctor** `if(remoteSocketAddress1 instanceof InetSocketAddress)`
- **ctor** `if(remoteSocketAddress2 instanceof InetSocketAddress)`
- **method** `void init()`  
  _static_
- **method** `void injectLogger(@Nonnull Channel channel)`  
  _static_
- **method** `boolean isFromSameOrigin(Channel channel1, Channel channel2)`  
  _static_
- **method** `new KQueueEventLoopGroup(nThreads, factory)`
- **ctor** `loadLogLevel()`
- **method** `new LoggingHandler("PacketLogging", LogLevel.INFO)`
- **method** `T newChannel()`  
  _public_
- **ctor** `newInstance(new Object[] { this.family })`
- **method** `new NioEventLoopGroup(nThreads, factory)`
- **method** `new PacketArrayEncoder()`
- **method** `new ReflectiveChannelFactory(EpollDatagramChannel.class, family)`
- **method** `new ReflectiveChannelFactory(KQueueDatagramChannel.class, family)`
- **method** `new ReflectiveChannelFactory(NioDatagramChannel.class, family)`
- **method** `public ReflectiveChannelFactory(@Nonnull Class<? extends T> clazz, SocketProtocolFamily family)`
- **ctor** `registered(oldPlayerConnection)`
- **ctor** `remoteAddress()`
- **ctor** `remoteSocketAddress()`
- **ctor** `remoteSocketAddress()`
- **ctor** `remove("logger")`
- **method** `void setChannelHandler(@Nonnull Channel channel, @Nonnull PacketHandler packetHandler)`  
  _static_
- **ctor** `setLevel(Level.OFF)`
- **ctor** `setLevel(Level.ALL)`
- **ctor** `toString()`
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `void uninjectLogger(@Nonnull Channel channel)`  
  _static_
- **ctor** `unregistered(packetHandler)`

### class `ReflectiveChannelFactory`

```java
static class ReflectiveChannelFactory extends Channel> implements ChannelFactory<T>
```

#### Fields

- `T> constructor`
- `SocketProtocolFamily family`  
  _final_

#### Methods / Constructors

- **ctor** `catch(NoSuchMethodException e)`
- **ctor** `catch(Throwable t)`
- **ctor** `checkNotNull(clazz, "clazz")`
- **ctor** `getConstructor(new Class[] { SocketProtocolFamily.class })`
- **method** `String getSimpleName()`  
  _public_
- **method** `T newChannel()`  
  _public_
- **ctor** `newInstance(new Object[] { this.family })`
- **method** `public ReflectiveChannelFactory(@Nonnull Class<? extends T> clazz, SocketProtocolFamily family)`
- **method** `String toString()`  
  _public_

