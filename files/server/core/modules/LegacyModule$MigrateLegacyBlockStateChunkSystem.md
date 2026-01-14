# server/core/modules/LegacyModule$MigrateLegacyBlockStateChunkSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/LegacyModule$MigrateLegacyBlockStateChunkSystem.java`

## Types

### class `MigrateLegacyBlockStateChunkSystem`

```java
class MigrateLegacyBlockStateChunkSystem extends ChunkColumnMigrationSystem /* */
```

#### Fields

- `Archetype<ChunkStore> archetype`  
  _final_
- `BlockComponentChunk blockComponentChunk`
- `BlockState blockState`
- `LegacyModule.LegacyBlockStateChunk component`
- `BlockComponentChunk> componentType`
- `Int2ObjectOpenHashMap<Holder<ChunkStore>> holders`
- `LegacyModule.LegacyBlockStateChunk> legacyComponentType`
- `HytaleLogger LOGGER`  
  _final_
- `Vector3i position`

#### Methods / Constructors

- **ctor** `__internal_getPosition()`
- **ctor** `firstSet()`
- **ctor** `for(Holder<ChunkStore> blockComponentHolder : component.holders)`
- **ctor** `forEnclosingClass()`
- **ctor** `getBlockState(blockComponentHolder)`
- **ctor** `getComponent(this.legacyComponentType)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `if(position == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `log("Skipping migration for BlockState with null position!", blockComponentHolder)`
- **method** `public MigrateLegacyBlockStateChunkSystem(ComponentType<ChunkStore, LegacyModule.LegacyBlockStateChunk> legacyComponentType, ComponentType<ChunkStore, BlockComponentChunk> componentType)`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `removeComponent(this.legacyComponentType)`
- **ctor** `setBlockComponentChunk(blockComponentChunk)`

