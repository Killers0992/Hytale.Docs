# server/core/command/commands/debug/packs/PacksListCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/packs/PacksListCommand.java`

## Types

### class `PacksListCommand`

```java
public class PacksListCommand extends CommandBase
```

#### Fields

- `AssetModule assetModule`
- `List<AssetPack> assetPacks`
- `Message MESSAGE_PACKS_NONE_LOADED`  
  _final_
- `Message MESSAGE_PACKS_NOT_INITIALIZED`  
  _final_
- `String name`
- `ObjectArrayList<Message> packs`
- `String root`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "ls" })`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `forEach(packs::add)`
- **method** `Message formatPack(@Nonnull AssetPack pack)`  
  _static_
- **ctor** `get()`
- **ctor** `getAssetPacks()`
- **ctor** `getName()`
- **ctor** `if(assetModule == null)`
- **method** `new ObjectArrayList()`
- **method** `public PacksListCommand()`
- **ctor** `param("root", root)`
- **ctor** `requireNonNull(packs)`
- **ctor** `sendMessage(MESSAGE_PACKS_NOT_INITIALIZED)`
- **ctor** `sendMessage(MESSAGE_PACKS_NONE_LOADED)`
- **ctor** `super("list", "server.commands.packs.list.desc")`
- **ctor** `translation("server.commands.packs.notInitialized")`
- **ctor** `translation("server.commands.packs.noneLoaded")`

