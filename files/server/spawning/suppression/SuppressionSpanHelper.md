# server/spawning/suppression/SuppressionSpanHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/SuppressionSpanHelper.java`

## Types

### class `SuppressionSpanHelper`

```java
public class SuppressionSpanHelper
```

#### Fields

- `Span currentSpan`
- `Span currentSpan`
- `int currentSpanIndex`  
  _private_
- `int i`
- `Span initialSpan`
- `Span latestSpan`
- `boolean matchedRole`
- `return max`
- `return max`
- `return max`
- `int max`  
  _private_
- `int maxSpanIndex`
- `int maxY`
- `return min`
- `return min`
- `int min`  
  _private_
- `int minY`
- `List<Span> optimisedSuppressionSpans`  
  _final_
- `Span span`
- `Span span`
- `Span span`
- `ThreadLocal<ArrayDeque<Span>> SPAN_POOL`  
  _final_
- `ArrayDeque<Span> spanPool`
- `ArrayDeque<Span> spanPool`
- `List<ChunkSuppressionEntry.SuppressionSpan> suppressionSpans`

#### Methods / Constructors

- **ctor** `add(initialSpan)`
- **ctor** `add(span)`
- **method** `int adjustSpawnRangeMax(int min, int max)`  
  _public_
- **method** `int adjustSpawnRangeMin(int min)`  
  _public_
- **ctor** `allocateSpan(spanPool)`
- **ctor** `allocateSpan(spanPool)`
- **method** `Span allocateSpan(@Nonnull ArrayDeque<Span> spanPool)`  
  _static_
- **ctor** `expandTo(maxY)`
- **method** `void expandTo(int max)`  
  _public_
- **ctor** `for(ChunkSuppressionEntry.SuppressionSpan suppressionSpan : suppressionSpans)`
- **ctor** `get()`
- **ctor** `get(this.currentSpanIndex)`
- **ctor** `get(this.currentSpanIndex)`
- **ctor** `get(this.currentSpanIndex)`
- **ctor** `get()`
- **ctor** `getLast()`
- **ctor** `getMaxY()`
- **ctor** `getMinY()`
- **ctor** `getSuppressionSpans()`
- **ctor** `if(!matchedRole)`
- **method** `boolean includes(int value)`  
  _public_
- **ctor** `init(0, 0)`
- **ctor** `init(minY, maxY)`
- **method** `void init(int min, int max)`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `void optimiseSuppressedSpans(int roleIndex, @Nullable ChunkSuppressionEntry entry)`  
  _public_
- **ctor** `pop()`
- **ctor** `push(span)`
- **ctor** `push(span)`
- **ctor** `remove(i)`
- **ctor** `removeFirst()`
- **ctor** `reset()`
- **method** `void reset()`  
  _public_
- **ctor** `reset()`
- **method** `void reset()`  
  _public_
- **ctor** `return(value >= this.min && value <= this.max)`
- **method** `new Span()`
- **ctor** `while(min >= currentSpan.max && this.currentSpanIndex < maxSpanIndex)`
- **ctor** `withInitial(ArrayDeque::new)`

### class `Span`

```java
static class Span
```

#### Fields

- `int max`  
  _private_
- `int min`  
  _private_

#### Methods / Constructors

- **method** `void expandTo(int max)`  
  _public_
- **method** `boolean includes(int value)`  
  _public_
- **method** `void init(int min, int max)`  
  _public_
- **method** `void reset()`  
  _public_
- **ctor** `return(value >= this.min && value <= this.max)`

