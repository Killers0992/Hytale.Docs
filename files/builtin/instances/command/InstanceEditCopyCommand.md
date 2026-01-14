# builtin/instances/command/InstanceEditCopyCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/command/InstanceEditCopyCommand.java`

## Types

### class `InstanceEditCopyCommand`

```java
public class InstanceEditCopyCommand extends AbstractAsyncCommand
```

#### Fields

- `Path destinationConfigFile`
- `String destinationName`
- `RequiredArg<String> destinationNameArg`  
  _final_
- `Path destinationPath`
- `String instanceToCopy`
- `RequiredArg<String> originNameArg`  
  _final_
- `Path originPath`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `copyDirectory(originPath, destinationPath)`
- **ctor** `deleteIfExists(destinationConfigFile)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getInstanceAssetPath(instanceToCopy)`
- **method** `public InstanceEditCopyCommand()`
- **ctor** `join()`
- **ctor** `log("Error loading origin instance config for copy", t)`
- **ctor** `log("Error copying instance folder for copy", t)`
- **ctor** `resolve(destinationName)`
- **ctor** `resolve("instance.bson")`
- **ctor** `super("copy", "server.commands.instances.edit.copy.desc")`

