# server/core/command/commands/utility/git/UpdateAssetsCommand$UpdateAssetsPullCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/git/UpdateAssetsCommand$UpdateAssetsPullCommand.java`

## Types

### class `UpdateAssetsPullCommand`

```java
class UpdateAssetsPullCommand extends UpdateAssetsCommand.UpdateAssetsGitCommand /* */
```

#### Fields

- `Path relative`
- `Path script`

#### Methods / Constructors

- **method** `String[] getCommand(@Nonnull Path gitPath)`  
  _protected_
- **ctor** `relativize(script)`
- **ctor** `resolve("../../updateAssets.sh")`
- **ctor** `super("pull", "server.commands.update.assets.pull.desc")`
- **method** `public UpdateAssetsPullCommand()`

