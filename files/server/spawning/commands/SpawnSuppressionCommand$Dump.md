# server/spawning/commands/SpawnSuppressionCommand$Dump.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnSuppressionCommand$Dump.java`

## Types

### class `Dump`

```java
class Dump extends AbstractWorldCommand /* */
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

