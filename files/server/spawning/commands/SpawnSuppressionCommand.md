# server/spawning/commands/SpawnSuppressionCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnSuppressionCommand.java`

## Types

### class `SpawnSuppressionCommand`

```java
public class SpawnSuppressionCommand extends AbstractCommandCollection
```

#### Fields

- `String dump`
- `Holder<EntityStore> holder`
- `Message MESSAGE_COMMANDS_SPAWNING_SUPPRESSION_DUMP_DUMPED`  
  _final_
- `Message MESSAGE_COMMANDS_SPAWNING_SUPPRESSION_DUMP_DUMPED`  
  _final_
- `Model model`
- `Nameplate nameplate`
- `Vector3f rotation`
- `StringBuilder sb`
- `?> SPAWN_SUPPRESSION_ASSET_TYPE`
- `SpawnSuppression spawnSuppression`
- `SpawnSuppressionController spawnSuppressionController`
- `RequiredArg<SpawnSuppression> suppressionArg`  
  _final_
- `List<ChunkSuppressionEntry.SuppressionSpan> suppressionSpans`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `public Add()`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `append("\n Spawn Suppressors:")`
- **ctor** `append("\n Chunk Annotations:")`
- **ctor** `append(": ")`
- **method** `new AssetArgumentType("server.commands.spawning.suppression.arg.suppression.name", SpawnSuppression.class, "server.commands.spawning.suppression.arg.suppression.usage")`
- **method** `public Dump()`
- **method** `public DumpAll()`
- **ctor** `dumpWorld(world)`
- **method** `String dumpWorld(@Nonnull World world)`  
  _static_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getRotation()`
- **ctor** `getSpawnMarkerModel()`
- **ctor** `getSuppressionSpans()`
- **ctor** `log(dump)`
- **ctor** `newHolder()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SPAWNING_SUPPRESSION_DUMP_DUMPED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SPAWNING_SUPPRESSION_DUMP_DUMPED)`
- **method** `public SpawnSuppressionCommand()`
- **ctor** `super("suppression", "server.commands.spawning.suppression.desc")`
- **ctor** `super("dump", "server.commands.spawning.suppression.dump.desc")`
- **ctor** `super("dumpall", "server.commands.spawning.suppression.dump.all.desc")`
- **ctor** `super("add", "server.commands.spawning.suppression.add.desc")`
- **ctor** `toString()`
- **ctor** `translation("server.commands.spawning.suppression.dump.dumped")`
- **ctor** `translation("server.commands.spawning.suppression.dump.dumped")`

### class `Dump`

```java
static class Dump extends AbstractWorldCommand /* */
```

#### Fields

- `String dump`
- `Message MESSAGE_COMMANDS_SPAWNING_SUPPRESSION_DUMP_DUMPED`  
  _final_

#### Methods / Constructors

- **method** `public Dump()`
- **ctor** `dumpWorld(world)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `log(dump)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SPAWNING_SUPPRESSION_DUMP_DUMPED)`
- **ctor** `super("dump", "server.commands.spawning.suppression.dump.desc")`
- **ctor** `translation("server.commands.spawning.suppression.dump.dumped")`

### class `DumpAll`

```java
static class DumpAll extends AbstractWorldCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_SPAWNING_SUPPRESSION_DUMP_DUMPED`  
  _final_

#### Methods / Constructors

- **method** `public DumpAll()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_SPAWNING_SUPPRESSION_DUMP_DUMPED)`
- **ctor** `super("dumpall", "server.commands.spawning.suppression.dump.all.desc")`
- **ctor** `translation("server.commands.spawning.suppression.dump.dumped")`

### class `Add`

```java
static class Add extends AbstractPlayerCommand /* */
```

#### Fields

- `Holder<EntityStore> holder`
- `Model model`
- `Nameplate nameplate`
- `Vector3f rotation`
- `SpawnSuppression spawnSuppression`
- `RequiredArg<SpawnSuppression> suppressionArg`  
  _final_
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `public Add()`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getRotation()`
- **ctor** `getSpawnMarkerModel()`
- **ctor** `newHolder()`
- **ctor** `super("add", "server.commands.spawning.suppression.add.desc")`

