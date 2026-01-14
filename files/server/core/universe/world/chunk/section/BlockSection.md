# server/core/universe/world/chunk/section/BlockSection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/BlockSection.java`

## Types

### class `BlockSection`

```java
public class BlockSection implements Component<ChunkStore> /* */
```

### class `TickRequest`

```java
final class TickRequest extends Record
```

#### Fields

- `int index`  
  _final_
- `Instant requestedGameTime`  
  _final_

#### Methods / Constructors

- **ctor** `comparing(t -> t.requestedGameTime)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `int index()`  
  _public_
- **method** `Instant requestedGameTime()`  
  _public_
- **method** `private TickRequest(int index, @Nonnull Instant requestedGameTime)`
- **method** `String toString()`  
  _final_

