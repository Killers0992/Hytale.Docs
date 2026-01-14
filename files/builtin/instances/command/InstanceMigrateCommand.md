# builtin/instances/command/InstanceMigrateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/command/InstanceMigrateCommand.java`

## Types

### class `InstanceMigrateCommand`

```java
public class InstanceMigrateCommand extends AbstractAsyncCommand
```

#### Fields

- `String asset`
- `long CHUNK_UPDATE_INTERVAL`  
  _final_
- `AtomicLong chunkCount`
- `AtomicLong chunksMigrated`
- `CompletableFuture<WorldConfig> configFuture`
- `CompletableFuture[] futures`
- `int i`
- `Path instancePath`
- `Path instancePath`
- `InstancesPlugin instancePlugin`
- `List<String> instancesToMigrate`
- `IChunkLoader loader`
- `IChunkSaver saver`
- `Universe universe`
- `String worldName`

#### Methods / Constructors

- **method** `new AtomicLong()`
- **method** `new AtomicLong()`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(int i = 0; i < instancesToMigrate.size()`
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `get()`
- **ctor** `getInstanceAssetPath(asset)`
- **ctor** `getInstanceAssetPath(asset)`
- **ctor** `getInstanceAssets()`
- **ctor** `getLoader()`
- **ctor** `getSaver()`
- **ctor** `if(throwable != null)`
- **method** `public InstanceMigrateCommand()`
- **ctor** `join()`
- **ctor** `markChanged()`
- **method** `CompletableFuture<Void> migrateInstance(@Nonnull CommandContext context, @Nonnull String asset, @Nonnull WorldConfig config, @Nonnull AtomicLong chunkCount, @Nonnull AtomicLong chunksMigrated)`  
  _static_
- **ctor** `safeName(asset)`
- **ctor** `setCompassUpdating(false)`
- **ctor** `setDeleteOnRemove(false)`
- **ctor** `setGameMode(GameMode.Creative)`
- **ctor** `setIsAllNPCFrozen(true)`
- **ctor** `setRemovalConditions(RemovalCondition.EMPTY)`
- **ctor** `setSavingConfig(false)`
- **ctor** `setSavingPlayers(false)`
- **ctor** `setTicking(false)`
- **ctor** `super("migrate", "")`

