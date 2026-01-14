# server/spawning/suppression/component/ChunkSuppressionEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/component/ChunkSuppressionEntry.java`

## Types

### class `ChunkSuppressionEntry`

```java
public class ChunkSuppressionEntry implements Component<ChunkStore> /* */
```

#### Fields

- `return false`
- `return false`
- `int i`
- `int maxY`  
  _final_
- `int minY`  
  _final_
- `SuppressionSpan span`
- `IntSet suppressedRoles`  
  _final_
- `List<SuppressionSpan> suppressionSpans`  
  _final_
- `UUID suppressorId`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ChunkSuppressionEntry(@Nonnull List<SuppressionSpan> suppressionSpans)`
- **method** `new ChunkSuppressionEntry(this.suppressionSpans)`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `boolean containsOnly(UUID suppressorId)`  
  _public_
- **ctor** `for(int i = 0; i < this.suppressionSpans.size()`
- **ctor** `get(i)`
- **ctor** `getChunkSuppressionEntryComponentType()`
- **method** `ChunkSuppressionEntry> getComponentType()`
- **method** `int getMaxY()`  
  _public_
- **method** `int getMinY()`  
  _public_
- **method** `IntSet getSuppressedRoles()`  
  _public_
- **method** `List<SuppressionSpan> getSuppressionSpans()`  
  _public_
- **method** `UUID getSuppressorId()`  
  _public_
- **method** `boolean includesRole(int roleIndex)`  
  _public_
- **method** `boolean isSuppressingRoleAt(int roleIndex, int yPosition)`  
  _public_
- **method** `public SuppressionSpan(UUID suppressorId, int minY, int maxY, @Nullable IntSet suppressedRoles)`
- **ctor** `unmodifiableList(suppressionSpans)`

### class `SuppressionSpan`

```java
static class SuppressionSpan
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

