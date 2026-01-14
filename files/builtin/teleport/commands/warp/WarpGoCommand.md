# builtin/teleport/commands/warp/WarpGoCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/warp/WarpGoCommand.java`

## Types

### class `WarpGoCommand`

```java
public class WarpGoCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `String warpName`
- `RequiredArg<String> warpNameArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `super("go", "server.commands.warp.go.desc")`
- **ctor** `tryGo(context, warpName, ref, store)`
- **method** `public WarpGoCommand()`

