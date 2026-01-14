# server/spawning/suppression/component/ChunkSuppressionEntry$SuppressionSpan.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/component/ChunkSuppressionEntry$SuppressionSpan.java`

## Types

### class `SuppressionSpan`

```java
public class SuppressionSpan
```

#### Fields

- `int maxY`  
  _final_
- `int minY`  
  _final_
- `IntSet suppressedRoles`  
  _final_
- `UUID suppressorId`  
  _final_

#### Methods / Constructors

- **method** `int getMaxY()`  
  _public_
- **method** `int getMinY()`  
  _public_
- **method** `IntSet getSuppressedRoles()`  
  _public_
- **method** `UUID getSuppressorId()`  
  _public_
- **method** `boolean includesRole(int roleIndex)`  
  _public_
- **method** `public SuppressionSpan(UUID suppressorId, int minY, int maxY, @Nullable IntSet suppressedRoles)`

