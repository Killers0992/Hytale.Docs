# server/core/io/netty/NettyUtil$ReflectiveChannelFactory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/netty/NettyUtil$ReflectiveChannelFactory.java`

## Types

### class `ReflectiveChannelFactory`

```java
public class ReflectiveChannelFactory extends Channel> /* */ implements ChannelFactory<T> /* */ implements ChannelFactory<T> /* */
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

