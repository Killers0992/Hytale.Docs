# server/core/io/PacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/PacketHandler.java`

## Types

### class `PacketHandler`

```java
abstract class PacketHandler implements IPacketReceiver /* */
```

#### Fields

- `InetAddress address`
- `InetAddress address`
- `PlayerAuthentication auth`  
  _protected_
- `double average`
- `Long before`
- `Packet[] cachedPackets`
- `Packet[] cachedPackets`
- `Channel channel`  
  _final_
- `Channel channel`
- `Channel channel`
- `DisconnectType clientDisconnectType`  
  _private_
- `CompletableFuture<Void> clientReadyForChunksFuture`  
  _protected_
- `Throwable clientReadyForChunksFutureStack`  
  _protected_
- `DisconnectReason disconnectReason`  
  _final_
- `int FIVE_MINUTE_INDEX`  
  _final_
- `int i`
- `int id`
- `AttributeKey<Long> LOGIN_START_ATTRIBUTE_KEY`  
  _final_
- `HytaleLogger LOGIN_TIMING_LOGGER`  
  _final_
- `Attribute<Long> loginStartAttribute`
- `int MAX_PACKET_ID`  
  _final_
- `MetricsRegistry<PingInfo> METRICS_REGISTRY`  
  _final_
- `long nanoTime`
- `int nextIdToHandle`
- `long now`
- `Instant nowInstant`
- `long nowTimestamp`
- `int ONE_MINUTE_INDEX`  
  _final_
- `int ONE_SECOND_INDEX`  
  _final_
- `Packet packet`
- `return packet`
- `Metric packetQueueMetric`  
  _final_
- `double PERCENTILE`  
  _final_
- `int PING_FREQUENCY`  
  _final_
- `int PING_FREQUENCY_MILLIS`  
  _final_
- `TimeUnit PING_FREQUENCY_UNIT`  
  _final_
- `int PING_HISTORY_LENGTH`  
  _final_
- `int PING_HISTORY_MILLIS`  
  _final_
- `IntPriorityQueue pingIdQueue`  
  _final_
- `SecureRandom pingIdRandom`  
  _final_
- `PingInfo[] pingInfo`  
  _final_
- `Lock pingLock`  
  _final_
- `HistoricMetric pingMetricSet`  
  _final_
- `float pingTimer`  
  _private_
- `LongPriorityQueue pingTimestampQueue`  
  _final_
- `PongType pingType`  
  _final_
- `long pingValue`
- `ProtocolVersion protocolVersion`  
  _final_
- `AtomicInteger queuedPackets`  
  _final_
- `Lock queueLock`  
  _final_
- `boolean queuePackets`  
  _protected_
- `QuicStreamChannel quicStreamChannel`
- `QuicStreamChannel quicStreamChannel`
- `boolean registered`  
  _protected_
- `long sentTimestamp`
- `String serverDisconnectReason`  
  _private_
- `SocketAddress socketAddress`
- `SocketAddress socketAddress`
- `TimeUnit TIME_UNIT`  
  _final_
- `long timeout`
- `Duration> timeouts`
- `ScheduledFuture<?> timeoutTask`  
  _private_
- `Packet toSend`
- `return true`

#### Methods / Constructors

- **ctor** `accept(packet)`
- **method** `void accept(@Nonnull Packet paramPacket)`  
  _abstract_
- **ctor** `add(packet.packetQueueSize)`
- **ctor** `addressMatchesAny(address, new NetworkUtil.AddressType[] { NetworkUtil.AddressType.ANY_LOCAL, NetworkUtil.AddressType.LOOPBACK })`
- **ctor** `addressMatchesAny(address)`
- **method** `new AtomicInteger()`
- **ctor** `attr(LOGIN_START_ATTRIBUTE_KEY)`
- **ctor** `build()`
- **ctor** `cache(packet)`
- **ctor** `cancel(false)`
- **ctor** `cancel(false)`
- **ctor** `cancel(true)`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearTimeout()`
- **ctor** `clearTimeout()`
- **method** `void clearTimeout()`  
  _protected_
- **method** `void closed(ChannelHandlerContext ctx)`  
  _public_
- **ctor** `convert(def, timeUnit)`
- **ctor** `dequeueInt()`
- **ctor** `dequeueLong()`
- **method** `void disconnect(@Nonnull String message)`  
  _public_
- **ctor** `disconnect("Either you took too long to login or we took too long to process your request! Retry again in a moment.")`
- **ctor** `disconnect0(message)`
- **method** `void disconnect0(@Nonnull String message)`  
  _protected_
- **method** `new DisconnectReason()`
- **ctor** `enqueue(id)`
- **ctor** `enqueue(timestamp)`
- **ctor** `flush()`
- **ctor** `for(PongType pingType : PongType.VALUES)`
- **ctor** `for(int i = 0; i < packets.length; i++)`
- **ctor** `for(PingInfo info : this.pingInfo)`
- **ctor** `get("LoginTiming")`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getAddress()`
- **ctor** `getAddress()`
- **ctor** `getAndIncrement()`
- **ctor** `getAndIncrement()`
- **ctor** `getAndIncrement()`
- **method** `PlayerAuthentication getAuth()`  
  _public_
- **ctor** `getAverage(0)`
- **method** `Channel getChannel()`  
  _public_
- **method** `DisconnectType getClientDisconnectType()`  
  _public_
- **method** `CompletableFuture<Void> getClientReadyForChunksFuture()`  
  _public_
- **method** `DisconnectReason getDisconnectReason()`  
  _public_
- **method** `String getIdentifier()`  
  _abstract_
- **ctor** `getJoinTimeouts()`
- **method** `long getOperationTimeoutThreshold()`  
  _public_
- **method** `Metric getPacketQueueMetric()`  
  _public_
- **method** `PacketStatsRecorder getPacketStatsRecorder()`  
  _public_
- **method** `PingInfo getPingInfo(@Nonnull PongType pongType)`  
  _public_
- **method** `HistoricMetric getPingMetricSet()`  
  _public_
- **method** `PongType getPingType()`  
  _public_
- **method** `ProtocolVersion getProtocolVersion()`  
  _public_
- **method** `int getQueuedPacketsCount()`  
  _public_
- **method** `String getServerDisconnectReason()`  
  _public_
- **method** `void handle(@Nonnull Packet packet)`  
  _public_
- **ctor** `handleOutboundAndCachePacket(finalPacket)`
- **ctor** `handleOutboundAndCachePacket(packet)`
- **ctor** `handleOutboundAndCachePacket(packet)`
- **method** `Packet handleOutboundAndCachePacket(@Nonnull Packet packet)`  
  _private_
- **ctor** `handleOutboundAndCachePackets(packets, cachedPackets)`
- **ctor** `handleOutboundAndCachePackets(packets, cachedPackets)`
- **method** `void handleOutboundAndCachePackets(@Nonnull Packet[] packets, @Nonnull Packet[] cachedPackets)`  
  _private_
- **ctor** `handlePacket(packet)`
- **method** `void handlePacket(@Nonnull Pong packet)`  
  _protected_
- **method** `void handlePong(@Nonnull Pong packet)`  
  _public_
- **ctor** `if(this.queuePackets)`
- **ctor** `if(this.queuePackets)`
- **ctor** `if(cache)`
- **ctor** `if(this.queuePackets)`
- **ctor** `if(packet instanceof CachedPacket)`
- **ctor** `if(this.pingTimer <= 0.0F)`
- **ctor** `if(this.clientReadyForChunksFuture != null)`
- **ctor** `if(channel instanceof QuicStreamChannel)`
- **ctor** `if(socketAddress instanceof InetSocketAddress)`
- **ctor** `if(channel instanceof QuicStreamChannel)`
- **ctor** `if(socketAddress instanceof InetSocketAddress)`
- **ctor** `if(this.clientReadyForChunksFuture != null)`
- **ctor** `if(before == null)`
- **method** `new IllegalStateException("Tried to hook client ready but something is already waiting for it!", this.clientReadyForChunksFutureStack)`
- **method** `new IntArrayFIFOQueue(15)`
- **ctor** `isActive()`
- **method** `boolean isCompressionEnabled()`  
  _public_
- **method** `boolean isLANConnection()`  
  _public_
- **method** `boolean isLocalConnection()`  
  _public_
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `log(message)`
- **method** `void logCloseMessage()`  
  _public_
- **ctor** `logConnectionTimings(this.channel, "setTimeout-" + stageId, Level.FINEST)`
- **method** `void logConnectionTimings(@Nonnull Channel channel, @Nonnull String message, @Nonnull Level level)`  
  _static_
- **method** `new LongArrayFIFOQueue(15)`
- **method** `new Metric()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `newInstance("LOGIN_START")`
- **ctor** `nextInt()`
- **ctor** `now()`
- **method** `public PacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion)`
- **method** `new PingInfo(pingType)`
- **method** `public PingInfo(PongType pingType)`
- **ctor** `recordSent(id, nowTimestamp)`
- **method** `void recordSent(int id, long timestamp)`  
  _protected_
- **method** `new ReentrantLock()`
- **method** `new ReentrantLock()`
- **method** `void registered(@Nullable PacketHandler oldHandler)`  
  _final_
- **ctor** `registered0(oldHandler)`
- **method** `void registered0(@Nullable PacketHandler oldHandler)`  
  _protected_
- **ctor** `remoteAddress()`
- **ctor** `remoteAddress()`
- **ctor** `remoteSocketAddress()`
- **ctor** `remoteSocketAddress()`
- **ctor** `return(socketAddress instanceof io.netty.channel.unix.DomainSocketAddress || socketAddress instanceof io.netty.channel.local.LocalAddress)`
- **ctor** `return(socketAddress instanceof io.netty.channel.unix.DomainSocketAddress || socketAddress instanceof io.netty.channel.local.LocalAddress)`
- **method** `new SecureRandom()`
- **ctor** `sendPing()`
- **method** `void sendPing()`  
  _public_
- **method** `void setClientDisconnectType(DisconnectType clientDisconnectType)`  
  _public_
- **method** `void setClientReadyForChunksFuture(@Nonnull CompletableFuture<Void> clientReadyFuture)`  
  _public_
- **method** `void setCompressionEnabled(boolean compressionEnabled)`  
  _public_
- **ctor** `setLevel(Level.ALL)`
- **method** `void setQueuePackets(boolean queuePackets)`  
  _public_
- **ctor** `setServerDisconnectReason(message)`
- **method** `void setServerDisconnectReason(String serverDisconnectReason)`  
  _public_
- **method** `void setTimeout(@Nonnull String stageId, @Nonnull BooleanSupplier meets, long def, @Nonnull TimeUnit timeUnit)`  
  _protected_
- **method** `boolean stillActive()`  
  _public_
- **method** `new Throwable()`
- **method** `void tickPing(float dt)`  
  _public_
- **ctor** `toMillis()`
- **method** `String toString()`  
  _public_
- **method** `void tryFlush()`  
  _public_
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **method** `void unregistered(@Nullable PacketHandler newHandler)`  
  _final_
- **ctor** `unregistered0(newHandler)`
- **method** `void unregistered0(@Nullable PacketHandler newHandler)`  
  _protected_
- **method** `void write(@Nonnull Packet... packets)`  
  _public_
- **method** `void write(@Nonnull Packet[] packets, @Nonnull Packet finalPacket)`  
  _public_
- **method** `void write(@Nonnull Packet packet)`  
  _public_
- **method** `void writeNoCache(@Nonnull Packet packet)`  
  _public_
- **ctor** `writePacket(packet, true)`
- **ctor** `writePacket(packet, false)`
- **method** `void writePacket(@Nonnull Packet packet, boolean cache)`  
  _public_

### class `PingInfo`

```java
static class PingInfo
```

#### Fields

- `int FIVE_MINUTE_INDEX`  
  _final_
- `MetricsRegistry<PingInfo> METRICS_REGISTRY`  
  _final_
- `long nanoTime`
- `int nextIdToHandle`
- `int ONE_MINUTE_INDEX`  
  _final_
- `int ONE_SECOND_INDEX`  
  _final_
- `Metric packetQueueMetric`  
  _final_
- `double PERCENTILE`  
  _final_
- `int PING_FREQUENCY`  
  _final_
- `int PING_FREQUENCY_MILLIS`  
  _final_
- `TimeUnit PING_FREQUENCY_UNIT`  
  _final_
- `int PING_HISTORY_LENGTH`  
  _final_
- `int PING_HISTORY_MILLIS`  
  _final_
- `IntPriorityQueue pingIdQueue`  
  _final_
- `Lock pingLock`  
  _final_
- `HistoricMetric pingMetricSet`  
  _final_
- `LongPriorityQueue pingTimestampQueue`  
  _final_
- `PongType pingType`  
  _final_
- `long pingValue`
- `Lock queueLock`  
  _final_
- `long sentTimestamp`
- `TimeUnit TIME_UNIT`  
  _final_

#### Methods / Constructors

- **ctor** `add(packet.packetQueueSize)`
- **ctor** `build()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `dequeueInt()`
- **ctor** `dequeueLong()`
- **ctor** `enqueue(id)`
- **ctor** `enqueue(timestamp)`
- **method** `Metric getPacketQueueMetric()`  
  _public_
- **method** `HistoricMetric getPingMetricSet()`  
  _public_
- **method** `PongType getPingType()`  
  _public_
- **method** `void handlePacket(@Nonnull Pong packet)`  
  _protected_
- **method** `new IntArrayFIFOQueue(15)`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `new LongArrayFIFOQueue(15)`
- **method** `new Metric()`
- **ctor** `nanoTime()`
- **method** `public PingInfo(PongType pingType)`
- **method** `void recordSent(int id, long timestamp)`  
  _protected_
- **method** `new ReentrantLock()`
- **method** `new ReentrantLock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`

### class `DisconnectReason`

```java
static class DisconnectReason
```

#### Fields

- `DisconnectType clientDisconnectType`  
  _private_
- `String serverDisconnectReason`  
  _private_

#### Methods / Constructors

- **method** `DisconnectType getClientDisconnectType()`  
  _public_
- **method** `String getServerDisconnectReason()`  
  _public_
- **method** `void setClientDisconnectType(DisconnectType clientDisconnectType)`  
  _public_
- **method** `void setServerDisconnectReason(String serverDisconnectReason)`  
  _public_
- **method** `String toString()`  
  _public_

