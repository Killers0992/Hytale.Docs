# server/core/modules/migrations/MigrationModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/migrations/MigrationModule.java`

## Types

### class `MigrationModule`

```java
public class MigrationModule extends JavaPlugin
```

#### Fields

- `ChunkColumnMigrationSystem> chunkColumnMigrationSystem`
- `ChunkStore chunkComponentStore`
- `ChunkSectionMigrationSystem> chunkSectionMigrationSystem`
- `ChunkSavingSystems.Data data`
- `MigrationModule instance`  
  _static_
- `return instance`
- `IChunkLoader loader`
- `PluginManifest MANIFEST`  
  _final_
- `Migration> migrationCtor`
- `Migration>> migrationCtors`
- `Path> migrationMap`
- `ObjectArrayList objectArrayList`
- `OptionSet optionSet`
- `IChunkSaver saver`
- `String worldName`
- `AtomicInteger worldsCount`
- `List<String> worldsToMigrate`

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **ctor** `build()`
- **method** `MigrationModule get()`  
  _static_
- **ctor** `get(s)`
- **method** `ChunkColumnMigrationSystem> getChunkColumnMigrationSystem()`
- **method** `ChunkSectionMigrationSystem> getChunkSectionMigrationSystem()`
- **ctor** `getChunkStore()`
- **ctor** `getLoader()`
- **ctor** `getName()`
- **ctor** `getOptionSet()`
- **ctor** `getResource(ChunkStore.SAVE_RESOURCE)`
- **ctor** `getSaver()`
- **ctor** `incrementAndGet()`
- **ctor** `log("Starting to migrate world '%s'...", worldName)`
- **method** `public MigrationModule(@Nonnull JavaPluginInit init)`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **ctor** `put(id, migration)`
- **method** `void register(String id, Function<Path, Migration> migration)`  
  _public_
- **ctor** `registerSystemType(ChunkColumnMigrationSystem.class)`
- **ctor** `registerSystemType(ChunkSectionMigrationSystem.class)`
- **ctor** `runMigrations()`
- **method** `void runMigrations()`  
  _public_
- **method** `void setup()`  
  _protected_
- **ctor** `shutdownServer()`
- **ctor** `super(init)`
- **ctor** `valueOf(Options.MIGRATIONS)`

