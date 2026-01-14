# protocol/io/PacketStatsRecorder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/io/PacketStatsRecorder.java`

## Types

### interface `PacketStatsRecorder`

```java
public interface PacketStatsRecorder
```

#### Fields

- `AttributeKey<PacketStatsRecorder> CHANNEL_KEY`  
  _final_
- `int compressedMax`  
  _final_
- `int compressedMin`  
  _final_
- `long compressedTotal`  
  _final_
- `int count`  
  _final_
- `RecentStats EMPTY`  
  _final_
- `PacketStatsRecorder NOOP`  
  _final_
- `int RECENT_SECONDS`  
  _final_
- `int uncompressedMax`  
  _final_
- `int uncompressedMin`  
  _final_
- `long uncompressedTotal`  
  _final_

#### Methods / Constructors

- **method** `int compressedMax()`  
  _public_
- **method** `int compressedMin()`  
  _public_
- **method** `long compressedTotal()`  
  _public_
- **method** `int count()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `PacketStatsEntry getEntry(int paramInt)`
- **method** `String getName()`
- **method** `int getPacketId()`
- **method** `double getReceivedCompressedAvg()`
- **method** `long getReceivedCompressedMax()`
- **method** `long getReceivedCompressedMin()`
- **method** `long getReceivedCompressedTotal()`
- **method** `int getReceivedCount()`
- **method** `PacketStatsRecorder.RecentStats getReceivedRecently()`
- **method** `double getReceivedUncompressedAvg()`
- **method** `long getReceivedUncompressedMax()`
- **method** `long getReceivedUncompressedMin()`
- **method** `long getReceivedUncompressedTotal()`
- **method** `double getSentCompressedAvg()`
- **method** `long getSentCompressedMax()`
- **method** `long getSentCompressedMin()`
- **method** `long getSentCompressedTotal()`
- **method** `int getSentCount()`
- **method** `PacketStatsRecorder.RecentStats getSentRecently()`
- **method** `double getSentUncompressedAvg()`
- **method** `long getSentUncompressedMax()`
- **method** `long getSentUncompressedMin()`
- **method** `long getSentUncompressedTotal()`
- **method** `boolean hasData()`
- **method** `int hashCode()`  
  _final_
- **method** `new NoopPacketStatsRecorder()`
- **method** `public RecentStats(int count, long uncompressedTotal, long compressedTotal, int uncompressedMin, int uncompressedMax, int compressedMin, int compressedMax)`
- **method** `new RecentStats(0, 0L, 0L, 0, 0, 0, 0)`
- **method** `void recordReceive(int paramInt1, int paramInt2, int paramInt3)`
- **method** `void recordSend(int paramInt1, int paramInt2, int paramInt3)`
- **method** `String toString()`  
  _final_
- **method** `int uncompressedMax()`  
  _public_
- **method** `int uncompressedMin()`  
  _public_
- **method** `long uncompressedTotal()`  
  _public_
- **ctor** `valueOf("PacketStatsRecorder")`

### class `RecentStats`

```java
final class RecentStats extends Record /* */
```

#### Fields

- `int compressedMax`  
  _final_
- `int compressedMin`  
  _final_
- `long compressedTotal`  
  _final_
- `int count`  
  _final_
- `RecentStats EMPTY`  
  _final_
- `int uncompressedMax`  
  _final_
- `int uncompressedMin`  
  _final_
- `long uncompressedTotal`  
  _final_

#### Methods / Constructors

- **method** `int compressedMax()`  
  _public_
- **method** `int compressedMin()`  
  _public_
- **method** `long compressedTotal()`  
  _public_
- **method** `int count()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `public RecentStats(int count, long uncompressedTotal, long compressedTotal, int uncompressedMin, int uncompressedMax, int compressedMin, int compressedMax)`
- **method** `new RecentStats(0, 0L, 0L, 0, 0, 0, 0)`
- **method** `String toString()`  
  _final_
- **method** `int uncompressedMax()`  
  _public_
- **method** `int uncompressedMin()`  
  _public_
- **method** `long uncompressedTotal()`  
  _public_

### interface `PacketStatsEntry`

```java
static interface PacketStatsEntry
```

#### Fields

- `int RECENT_SECONDS`  
  _final_

#### Methods / Constructors

- **method** `String getName()`
- **method** `int getPacketId()`
- **method** `double getReceivedCompressedAvg()`
- **method** `long getReceivedCompressedMax()`
- **method** `long getReceivedCompressedMin()`
- **method** `long getReceivedCompressedTotal()`
- **method** `int getReceivedCount()`
- **method** `PacketStatsRecorder.RecentStats getReceivedRecently()`
- **method** `double getReceivedUncompressedAvg()`
- **method** `long getReceivedUncompressedMax()`
- **method** `long getReceivedUncompressedMin()`
- **method** `long getReceivedUncompressedTotal()`
- **method** `double getSentCompressedAvg()`
- **method** `long getSentCompressedMax()`
- **method** `long getSentCompressedMin()`
- **method** `long getSentCompressedTotal()`
- **method** `int getSentCount()`
- **method** `PacketStatsRecorder.RecentStats getSentRecently()`
- **method** `double getSentUncompressedAvg()`
- **method** `long getSentUncompressedMax()`
- **method** `long getSentUncompressedMin()`
- **method** `long getSentUncompressedTotal()`
- **method** `boolean hasData()`

