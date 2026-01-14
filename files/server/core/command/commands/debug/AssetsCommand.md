# server/core/command/commands/debug/AssetsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/AssetsCommand.java`

## Types

### class `AssetsCommand`

```java
public class AssetsCommand extends AbstractCommandCollection /* */
```

#### Fields

- `String longestName`
- `String name`

#### Methods / Constructors

- **method** `public AssetLongestAssetNameCommand()`
- **method** `public AssetsCommand()`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `super("assets", "server.commands.assets.desc")`
- **ctor** `super("longest", "")`
- **ctor** `toString()`

### class `AssetLongestAssetNameCommand`

```java
static class AssetLongestAssetNameCommand extends AbstractAsyncCommand
```

#### Fields

- `String longestName`
- `String name`

#### Methods / Constructors

- **method** `public AssetLongestAssetNameCommand()`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `super("longest", "")`
- **ctor** `toString()`

