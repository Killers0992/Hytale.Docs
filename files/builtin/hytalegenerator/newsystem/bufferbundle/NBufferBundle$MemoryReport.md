# builtin/hytalegenerator/newsystem/bufferbundle/NBufferBundle$MemoryReport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/bufferbundle/NBufferBundle$MemoryReport.java`

## Types

### class `MemoryReport`

```java
public class MemoryReport
```

#### Fields

- `int bufferCount`  
  _final_
- `NBufferType bufferType`  
  _final_
- `StringBuilder builder`
- `StringBuilder builder`
- `List<GridEntry> gridEntries`  
  _final_
- `MemInstrument.Report report`  
  _final_
- `long size_mb`
- `long total_mb`

#### Methods / Constructors

- **ctor** `append(" mb\n")`
- **ctor** `append("\n")`
- **ctor** `append("Memory Usage Report\n")`
- **ctor** `append(" mb\n")`
- **method** `int bufferCount()`  
  _public_
- **method** `NBufferType bufferType()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `for(GridEntry entry : this.gridEntries)`
- **ctor** `for(GridEntry entry : this.gridEntries)`
- **method** `public GridEntry(MemInstrument.Report report, int bufferCount, @Nonnull NBufferType bufferType)`
- **method** `int hashCode()`  
  _final_
- **method** `public MemoryReport()`
- **method** `MemInstrument.Report report()`  
  _public_
- **ctor** `size_bytes()`
- **method** `new StringBuilder()`
- **method** `new StringBuilder()`
- **method** `String toString()`  
  _final_
- **method** `String toString(int indentation)`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

### class `GridEntry`

```java
final class GridEntry extends Record /* */
```

#### Fields

- `int bufferCount`  
  _final_
- `NBufferType bufferType`  
  _final_
- `StringBuilder builder`
- `MemInstrument.Report report`  
  _final_
- `long size_mb`

#### Methods / Constructors

- **ctor** `append(" mb\n")`
- **ctor** `append("\n")`
- **method** `int bufferCount()`  
  _public_
- **method** `NBufferType bufferType()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `public GridEntry(MemInstrument.Report report, int bufferCount, @Nonnull NBufferType bufferType)`
- **method** `int hashCode()`  
  _final_
- **method** `MemInstrument.Report report()`  
  _public_
- **method** `new StringBuilder()`
- **method** `String toString()`  
  _final_
- **method** `String toString(int indentation)`  
  _public_
- **ctor** `toString()`

