# protocol/io/PacketStatsRecorder$PacketStatsEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/io/PacketStatsRecorder$PacketStatsEntry.java`
- **Package:** `com.hypixel.hytale.protocol.io`

## Imports

- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### interface `PacketStatsEntry`

```java
public interface PacketStatsEntry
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

