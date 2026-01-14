# server/core/asset/type/blocktick/config/TickProcedure.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktick/config/TickProcedure.java`

## Types

### class `TickProcedure`

```java
abstract class TickProcedure
```

#### Fields

- `BuilderCodec<TickProcedure> BASE_CODEC`  
  _final_
- `SplittableRandom BASE_RANDOM`  
  _final_
- `CodecMapCodec<TickProcedure> CODEC`  
  _final_
- `ThreadLocal<SplittableRandom> RANDOM`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new CodecMapCodec("Type")`
- **ctor** `get()`
- **method** `SplittableRandom getRandom()`  
  _protected_
- **method** `BlockTickStrategy onTick(World paramWorld, WorldChunk paramWorldChunk, int paramInt1, int paramInt2, int paramInt3, int paramInt4)`  
  _abstract_
- **ctor** `requireNonNull(BASE_RANDOM)`
- **method** `new SplittableRandom()`
- **ctor** `withInitial(BASE_RANDOM::split)`

