# builtin/instances/command/InstanceEditNewCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/command/InstanceEditNewCommand.java`

## Types

### class `InstanceEditNewCommand`

```java
public class InstanceEditNewCommand extends AbstractAsyncCommand
```

#### Fields

- `WorldConfig defaultConfig`
- `RequiredArg<String> instanceNameArg`  
  _final_
- `String name`
- `AssetPack pack`
- `String packId`
- `OptionalArg<String> packName`  
  _final_
- `Path path`

#### Methods / Constructors

- **ctor** `catch(IOException e)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _public_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getAssetPack(packId)`
- **ctor** `getBaseAssetPack()`
- **ctor** `if(packId != null)`
- **method** `new IllegalArgumentException("Unknown asset pack: " + packId)`
- **method** `public InstanceEditNewCommand()`
- **ctor** `resolve(name)`
- **ctor** `super("new", "server.commands.instances.edit.new.desc")`
- **method** `new WorldConfig()`

