# builtin/hytalegenerator/newsystem/performanceinstruments/MemInstrument.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/performanceinstruments/MemInstrument.java`

## Types

### interface `MemInstrument`

```java
public interface MemInstrument
```

#### Fields

- `long ARRAY_HEADER_SIZE`  
  _final_
- `long ARRAYLIST_OBJECT_SIZE`  
  _final_
- `long BOOLEAN_SIZE`  
  _final_
- `long BYTES_IN_MEGABYTES`  
  _final_
- `long CLASS_OBJECT_SIZE`  
  _final_
- `long DOUBLE_SIZE`  
  _final_
- `long HASHMAP_ENTRY_SIZE`  
  _final_
- `long INT_SIZE`  
  _final_
- `long OBJECT_HEADER_SIZE`  
  _final_
- `long OBJECT_REFERENCE_SIZE`  
  _final_
- `long size_bytes`  
  _final_
- `long VECTOR3D_SIZE`  
  _final_
- `long VECTOR3I_SIZE`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `Report getMemoryUsage()`
- **method** `int hashCode()`  
  _final_
- **method** `public Report(long size_bytes)`
- **method** `long size_bytes()`  
  _public_
- **method** `String toString()`  
  _final_

### class `Report`

```java
final class Report extends Record
```

#### Fields

- `long size_bytes`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `public Report(long size_bytes)`
- **method** `long size_bytes()`  
  _public_
- **method** `String toString()`  
  _final_

