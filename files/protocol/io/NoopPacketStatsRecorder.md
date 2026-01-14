# protocol/io/NoopPacketStatsRecorder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/io/NoopPacketStatsRecorder.java`

## Types

### class `NoopPacketStatsRecorder`

```java
final class NoopPacketStatsRecorder implements PacketStatsRecorder /* */
```

#### Fields

- `PacketStatsRecorder.PacketStatsEntry EMPTY_ENTRY`  
  _final_
- `return EMPTY_ENTRY`
- `return false`
- `return null`

#### Methods / Constructors

- **method** `PacketStatsRecorder.PacketStatsEntry getEntry(int packetId)`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `int getPacketId()`  
  _public_
- **method** `double getReceivedCompressedAvg()`  
  _public_
- **method** `long getReceivedCompressedMax()`  
  _public_
- **method** `long getReceivedCompressedMin()`  
  _public_
- **method** `long getReceivedCompressedTotal()`  
  _public_
- **method** `int getReceivedCount()`  
  _public_
- **method** `PacketStatsRecorder.RecentStats getReceivedRecently()`  
  _public_
- **method** `double getReceivedUncompressedAvg()`  
  _public_
- **method** `long getReceivedUncompressedMax()`  
  _public_
- **method** `long getReceivedUncompressedMin()`  
  _public_
- **method** `long getReceivedUncompressedTotal()`  
  _public_
- **method** `double getSentCompressedAvg()`  
  _public_
- **method** `long getSentCompressedMax()`  
  _public_
- **method** `long getSentCompressedMin()`  
  _public_
- **method** `long getSentCompressedTotal()`  
  _public_
- **method** `int getSentCount()`  
  _public_
- **method** `PacketStatsRecorder.RecentStats getSentRecently()`  
  _public_
- **method** `double getSentUncompressedAvg()`  
  _public_
- **method** `long getSentUncompressedMax()`  
  _public_
- **method** `long getSentUncompressedMin()`  
  _public_
- **method** `long getSentUncompressedTotal()`  
  _public_
- **method** `boolean hasData()`  
  _public_
- **ctor** `PacketStatsEntry()`
- **method** `void recordReceive(int packetId, int uncompressedSize, int compressedSize)`  
  _public_
- **method** `void recordSend(int packetId, int uncompressedSize, int compressedSize)`  
  _public_

