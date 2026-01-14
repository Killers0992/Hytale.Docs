# server/core/command/commands/debug/HudManagerTestCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/HudManagerTestCommand.java`

## Types

### class `HudManagerTestCommand`

```java
public class HudManagerTestCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `HudManager hudManager`
- `boolean isTargetingOther`
- `Message MESSAGE_COMMANDS_HUD_TEST_SHOWN_SELF`  
  _final_
- `Message MESSAGE_COMMANDS_HUT_TEST_HIDDEN_SELF`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `FlagArg resetHudFlag`  
  _final_

#### Methods / Constructors

- **ctor** `equals(sourceRef)`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getHudManager()`
- **ctor** `hideHudComponents(playerRef, new HudComponent[] { HudComponent.Hotbar })`
- **method** `public HudManagerTestCommand()`
- **ctor** `if(isTargetingOther)`
- **ctor** `if(isTargetingOther)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_HUD_TEST_SHOWN_SELF)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_HUT_TEST_HIDDEN_SELF)`
- **ctor** `showHudComponents(playerRef, new HudComponent[] { HudComponent.Hotbar })`
- **ctor** `super("hudtest", "server.commands.hudtest.desc")`
- **ctor** `translation("server.commands.hudtest.shown.self")`
- **ctor** `translation("server.commands.hudtest.hidden.self")`
- **ctor** `withFlagArg("reset", "server.commands.hudtest.reset.desc")`

