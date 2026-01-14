# builtin/instances/command/InstanceEditLoadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/command/InstanceEditLoadCommand.java`

## Types

### class `InstanceEditLoadCommand`

```java
public class InstanceEditLoadCommand extends AbstractAsyncCommand
```

#### Fields

- `RequiredArg<String> instanceNameArg`  
  _final_
- `String name`
- `Store<EntityStore> playerStore`
- `World playerWorld`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _public_
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `public InstanceEditLoadCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("load", "server.commands.instances.edit.load.desc")`

