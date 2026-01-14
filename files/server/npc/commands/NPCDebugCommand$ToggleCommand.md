# server/npc/commands/NPCDebugCommand$ToggleCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCDebugCommand$ToggleCommand.java`

## Types

### class `ToggleCommand`

```java
public class ToggleCommand extends NPCMultiSelectCommandBase /* */
```

#### Fields

- `EnumSet<RoleDebugFlags> flags`
- `RequiredArg<String> flagsArg`  
  _final_
- `String flagsString`
- `EnumSet<RoleDebugFlags> newFlags`
- `return newFlags`
- `return null`

#### Methods / Constructors

- **ctor** `add(flag)`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `for(RoleDebugFlags flag : argFlags)`
- **ctor** `get(context)`
- **ctor** `remove(flag)`
- **ctor** `super("toggle", "server.commands.npc.debug.toggle.desc")`
- **method** `public ToggleCommand()`

