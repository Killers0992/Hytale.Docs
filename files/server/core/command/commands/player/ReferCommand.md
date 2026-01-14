# server/core/command/commands/player/ReferCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/ReferCommand.java`

## Types

### class `ReferCommand`

```java
public class ReferCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `String host`
- `RequiredArg<String> hostArg`  
  _final_
- `boolean isTargetingOther`
- `int port`
- `RequiredArg<Integer> portArg`  
  _final_
- `byte[] testData`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "transfer" })`
- **ctor** `catch(Exception e)`
- **ctor** `equals(sourceRef)`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getBytes()`
- **ctor** `if(isTargetingOther)`
- **ctor** `if(port <= 0 || port > 65535)`
- **ctor** `if(isTargetingOther)`
- **ctor** `intValue()`
- **method** `public ReferCommand()`
- **ctor** `referToServer(host, port, testData)`
- **ctor** `super("refer", "Refer a player to another server for testing")`

