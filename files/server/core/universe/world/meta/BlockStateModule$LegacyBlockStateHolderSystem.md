# server/core/universe/world/meta/BlockStateModule$LegacyBlockStateHolderSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/BlockStateModule$LegacyBlockStateHolderSystem.java`

## Types

### class `LegacyBlockStateHolderSystem`

```java
public class LegacyBlockStateHolderSystem extends BlockState> /* */ extends HolderSystem<ChunkStore> /* */ implements DisableProcessingAssert /* */ implements DisableProcessingAssert /* */
```

#### Fields

- `BlockState blockState`
- `T> componentType`

#### Methods / Constructors

- **ctor** `getComponent(this.componentType)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `if(blockState instanceof DestroyableBlockState)`
- **method** `public LegacyBlockStateHolderSystem(ComponentType<ChunkStore, T> componentType)`
- **ctor** `onDestroy()`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `onUnload()`
- **method** `String toString()`  
  _public_
- **ctor** `unloadFromWorld()`
- **ctor** `unloadFromWorld()`

