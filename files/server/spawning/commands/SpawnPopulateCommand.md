# server/spawning/commands/SpawnPopulateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnPopulateCommand.java`

## Types

### class `SpawnPopulateCommand`

```java
public class SpawnPopulateCommand extends AbstractWorldCommand /* */
```

#### Fields

- `OptionalArg<Environment> environmentArg`  
  _final_
- `int environmentIndex`
- `NPCEntity npcComponent`
- `int npcEnvironment`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getEnvironment()`
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `setSpawningNPC(true)`
- **method** `public SpawnPopulateCommand()`
- **ctor** `super("populate", "server.commands.spawning.populate.desc")`

