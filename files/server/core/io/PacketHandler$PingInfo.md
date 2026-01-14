# server/core/io/PacketHandler$PingInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/PacketHandler$PingInfo.java`

## Types

### class `PingInfo`

```java
public class PingInfo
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

