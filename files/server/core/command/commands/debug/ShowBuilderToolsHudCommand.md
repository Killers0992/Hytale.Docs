# server/core/command/commands/debug/ShowBuilderToolsHudCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/ShowBuilderToolsHudCommand.java`

## Types

### class `ShowBuilderToolsHudCommand`

```java
public class ShowBuilderToolsHudCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `FlagArg hideArg`  
  _final_
- `HudManager hudManager`
- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getHudManager()`
- **ctor** `hideHudComponents(playerRef, new HudComponent[] { HudComponent.BuilderToolsLegend })`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **method** `public ShowBuilderToolsHudCommand()`
- **ctor** `showHudComponents(playerRef, new HudComponent[] { HudComponent.BuilderToolsMaterialSlotSelector })`
- **ctor** `showHudComponents(playerRef, new HudComponent[] { HudComponent.BuilderToolsLegend })`
- **ctor** `showHudComponents(playerRef, new HudComponent[] { HudComponent.BuilderToolsMaterialSlotSelector })`
- **ctor** `super("builderToolsLegend", "server.commands.builderToolsLegend.desc")`
- **ctor** `withFlagArg("hide", "server.commands.builderToolsLegend.hide.desc")`

