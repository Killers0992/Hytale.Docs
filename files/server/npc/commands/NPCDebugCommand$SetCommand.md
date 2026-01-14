# server/npc/commands/NPCDebugCommand$SetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCDebugCommand$SetCommand.java`

## Types

### class `SetCommand`

```java
public class SetCommand extends NPCMultiSelectCommandBase /* */
```

#### Fields

- `EnumSet<RoleDebugFlags> flags`
- `RequiredArg<String> flagsArg`  
  _final_
- `String flagsString`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `get(context)`
- **method** `public SetCommand()`
- **ctor** `super("set", "server.commands.npc.debug.set.desc")`

