# builtin/buildertools/commands/SelectionHistoryCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/SelectionHistoryCommand.java`

## Types

### class `SelectionHistoryCommand`

```java
public class SelectionHistoryCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BuilderToolsPlugin.BuilderState builderState`
- `boolean enabled`
- `RequiredArg<Boolean> enabledArg`  
  _final_
- `Player playerComponent`
- `BuilderToolsUserData userData`

#### Methods / Constructors

- **ctor** `booleanValue()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getState(playerComponent, playerRef)`
- **ctor** `getUserData()`
- **method** `public SelectionHistoryCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setRecordSelectionHistory(enabled)`
- **ctor** `super("selectionHistory", "server.commands.selectionHistory.desc")`

