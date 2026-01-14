# server/core/io/PacketStatsRecorderImpl$PacketStatsEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/PacketStatsRecorderImpl$PacketStatsEntry.java`

## Types

### class `PacketStatsEntry`

```java
public class PacketStatsEntry implements PacketStatsRecorder.PacketStatsEntry /* */
```

### Record `record`

```java
Record record
```

#### Methods / Constructors

- **ctor** `max(uncompressedMax, record.uncompressedSize)`
- **ctor** `max(compressedMax, record.compressedSize)`
- **ctor** `min(uncompressedMin, record.uncompressedSize)`
- **ctor** `min(compressedMin, record.compressedSize)`

### class `SizeRecord`

```java
final class SizeRecord extends Record
```

#### Fields

- `int compressedSize`  
  _final_
- `long nanos`  
  _final_
- `int uncompressedSize`  
  _final_

#### Methods / Constructors

- **method** `int compressedSize()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `long nanos()`  
  _public_
- **method** `public SizeRecord(long nanos, int uncompressedSize, int compressedSize)`
- **method** `String toString()`  
  _final_
- **method** `int uncompressedSize()`  
  _public_

