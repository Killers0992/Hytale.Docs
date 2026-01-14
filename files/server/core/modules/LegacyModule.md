# server/core/modules/LegacyModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/LegacyModule.java`

## Types

### class `LegacyModule`

```java
public class LegacyModule extends JavaPlugin
```

#### Fields

- `Archetype<ChunkStore> archetype`  
  _final_
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `BlockChunk blockChunk`
- `BlockChunk> blockChunkComponentType`
- `BlockComponentChunk blockComponentChunk`
- `BlockComponentChunk> blockComponentChunkComponentType`
- `BlockPositionProvider> blockPositionProviderComponentType`
- `BlockSection blockSection`
- `BlockSection> blockSectionComponentType`
- `BlockState blockState`
- `ChunkColumn> chunkColumnComponentType`
- `ChunkSection> chunkSectionComponentType`
- `BuilderCodec<LegacyBlockStateChunk> CODEC`  
  _final_
- `ChunkColumn column`
- `LegacyModule.LegacyBlockStateChunk component`
- `BlockComponentChunk> componentType`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `EntityChunk> entityChunkComponentType`
- `EnvironmentChunk> environmentChunkComponentType`
- `FluidSection> fluidSectionComponentType`
- `Holder<ChunkStore>[] holders`  
  _public_
- `Int2ObjectOpenHashMap<Holder<ChunkStore>> holders`
- `int i`
- `int i`
- `LegacyModule instance`  
  _static_
- `return instance`
- `LegacyBlockStateChunk> legacyBlockStateComponentType`
- `LegacyModule.LegacyBlockStateChunk> legacyComponentType`
- `HytaleLogger LOGGER`  
  _final_
- `PluginManifest MANIFEST`  
  _final_
- `BlockSection[] migratedSections`
- `Vector3i position`
- `Query<ChunkStore> QUERY`  
  _final_
- `Holder<ChunkStore> section`
- `WorldChunk> worldChunkComponentType`

#### Methods / Constructors

- **ctor** `__internal_getPosition()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `firstSet()`
- **ctor** `for(int i = 0; i < this.holders.length; i++)`
- **ctor** `for(int i = 0; i < arrayOfHolder.length; i++)`
- **ctor** `for(Holder<ChunkStore> blockComponentHolder : component.holders)`
- **ctor** `forEnclosingClass()`
- **method** `LegacyModule get()`  
  _static_
- **method** `BlockChunk> getBlockChunkComponentType()`
- **method** `BlockComponentChunk> getBlockComponentChunkComponentType()`
- **method** `BlockPositionProvider> getBlockPositionProviderComponentType()`
- **method** `BlockSection> getBlockSectionComponentType()`
- **ctor** `getBlockState(blockComponentHolder)`
- **method** `ChunkColumn> getChunkColumnComponentType()`
- **method** `ChunkSection> getChunkSectionComponentType()`
- **ctor** `getComponent(this.legacyComponentType)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `EntityChunk> getEntityChunkComponentType()`
- **method** `EnvironmentChunk> getEnvironmentChunkComponentType()`
- **method** `FluidSection> getFluidSectionComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSectionHolders()`
- **method** `WorldChunk> getWorldChunkComponentType()`
- **ctor** `if(migratedSections != null)`
- **ctor** `if(section != null && blockSection != null)`
- **ctor** `if(position == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `public LegacyBlockStateChunk()`
- **method** `public LegacyBlockStateChunk(Holder<ChunkStore>[] holders)`
- **method** `public LegacyModule(@Nonnull JavaPluginInit init)`
- **ctor** `log("Skipping migration for BlockState with null position!", blockComponentHolder)`
- **ctor** `markNeedsSaving()`
- **method** `public MigrateLegacyBlockStateChunkSystem(ComponentType<ChunkStore, LegacyModule.LegacyBlockStateChunk> legacyComponentType, ComponentType<ChunkStore, BlockComponentChunk> componentType)`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `registerComponent(WorldChunk.class, "WorldChunk", WorldChunk.CODEC)`
- **ctor** `registerComponent(BlockChunk.class, "BlockChunk", BlockChunk.CODEC)`
- **ctor** `registerComponent(EntityChunk.class, "EntityChunk", EntityChunk.CODEC)`
- **ctor** `registerComponent(BlockComponentChunk.class, "BlockComponentChunk", BlockComponentChunk.CODEC)`
- **ctor** `registerComponent(EnvironmentChunk.class, "EnvironmentChunk", EnvironmentChunk.CODEC)`
- **ctor** `registerComponent(ChunkColumn.class, "ChunkColumn", ChunkColumn.CODEC)`
- **ctor** `registerComponent(ChunkSection.class, "ChunkSection", ChunkSection.CODEC)`
- **ctor** `registerComponent(BlockSection.class, "Block", BlockSection.CODEC)`
- **ctor** `registerComponent(FluidSection.class, "Fluid", FluidSection.CODEC)`
- **ctor** `registerComponent(LegacyBlockStateChunk.class, "BlockStateChunk", LegacyBlockStateChunk.CODEC, true)`
- **ctor** `removeComponent(this.legacyComponentType)`
- **ctor** `setBlockComponentChunk(blockComponentChunk)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `takeMigratedSections()`
- **method** `new UnsupportedOperationException("BlockPositionProvider cannot be constructed")`
- **method** `new UnsupportedOperationException("Serialise is not allowed for BlockStateChunk")`

### class `LegacyBlockStateChunk`

```java
static class LegacyBlockStateChunk implements Component<ChunkStore> /* */
```

#### Fields

- `Holder[] arrayOfHolder`
- `BuilderCodec<LegacyBlockStateChunk> CODEC`  
  _final_
- `Holder<ChunkStore>[] holders`  
  _public_
- `int i`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `for(int i = 0; i < this.holders.length; i++)`
- **method** `public LegacyBlockStateChunk()`
- **method** `public LegacyBlockStateChunk(Holder<ChunkStore>[] holders)`
- **method** `new UnsupportedOperationException("Serialise is not allowed for BlockStateChunk")`

### class `MigrateLegacySections`

```java
static class MigrateLegacySections extends ChunkColumnMigrationSystem
```

#### Fields

- `Holder[] arrayOfHolder`
- `BlockChunk blockChunk`
- `BlockSection blockSection`
- `ChunkColumn column`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `int i`
- `BlockSection[] migratedSections`
- `Query<ChunkStore> QUERY`  
  _final_
- `Holder<ChunkStore> section`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < arrayOfHolder.length; i++)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSectionHolders()`
- **ctor** `if(migratedSections != null)`
- **ctor** `if(section != null && blockSection != null)`
- **ctor** `markNeedsSaving()`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `takeMigratedSections()`

### class `MigrateLegacyBlockStateChunkSystem`

```java
static class MigrateLegacyBlockStateChunkSystem extends ChunkColumnMigrationSystem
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

