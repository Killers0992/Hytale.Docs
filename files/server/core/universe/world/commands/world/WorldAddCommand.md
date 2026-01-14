# server/core/universe/world/commands/world/WorldAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/world/WorldAddCommand.java`

## Types

### class `WorldAddCommand`

```java
public class WorldAddCommand extends CommandBase /* */
```

#### Fields

- `String chunkStorageType`
- `DefaultArg<String> genArg`  
  _final_
- `String generatorType`
- `String name`
- `RequiredArg<String> nameArg`  
  _final_
- `return null`
- `IWorldGenProvider> providerCodec`
- `CommandSender sender`
- `DefaultArg<String> storageArg`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getCodecFor(generatorType)`
- **ctor** `if(providerCodec == null)`
- **method** `new IllegalArgumentException("Unknown generatorType '" + generatorType + "'")`
- **ctor** `log("Failed to add world '%s'", name)`
- **ctor** `sender()`
- **ctor** `super("add", "server.commands.addworld.desc")`
- **method** `public WorldAddCommand()`

