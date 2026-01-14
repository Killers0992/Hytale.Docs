# protocol/io/PacketStatsRecorder$RecentStats.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/io/PacketStatsRecorder$RecentStats.java`

## Types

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

