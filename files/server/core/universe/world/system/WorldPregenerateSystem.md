# server/core/universe/world/system/WorldPregenerateSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/system/WorldPregenerateSystem.java`

## Types

### class `WorldPregenerateSystem`

```java
public class WorldPregenerateSystem extends StoreSystem<ChunkStore> /* */
```

#### Fields

- `int allFutures`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `AtomicInteger done`
- `int highX`
- `int highZ`
- `int lowX`
- `int lowZ`
- `ObjectArrayList<CompletableFuture> objectArrayList`
- `Box2D region`
- `long start`
- `World world`
- `int x`
- `int z`

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **ctor** `floor(region.min.x)`
- **ctor** `floor(region.min.y)`
- **ctor** `floor(region.max.x)`
- **ctor** `floor(region.max.y)`
- **ctor** `for(int x = lowX; x <= highX; x += 32)`
- **ctor** `for(int z = lowZ; z <= highZ; z += 32)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getPregenerateRegion()`
- **ctor** `getWorld()`
- **ctor** `if(region != null)`
- **ctor** `log("Ensuring region is generated: %s", region)`
- **ctor** `nanoTime()`
- **method** `new ObjectArrayList()`
- **method** `void onSystemAddedToStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `size()`

