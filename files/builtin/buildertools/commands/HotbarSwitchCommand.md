# builtin/buildertools/commands/HotbarSwitchCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/HotbarSwitchCommand.java`

## Types

### class `HotbarSwitchCommand`

```java
public class HotbarSwitchCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `HotbarManager hotbarManager`
- `RequiredArg<Integer> hotbarSlotArg`  
  _final_
- `Player playerComponent`
- `FlagArg saveInsteadOfLoadArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getHotbarManager()`
- **method** `public HotbarSwitchCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("hotbar", "server.commands.hotbar.desc")`
- **ctor** `withFlagArg("save", "server.commands.hotbar.save.desc")`

