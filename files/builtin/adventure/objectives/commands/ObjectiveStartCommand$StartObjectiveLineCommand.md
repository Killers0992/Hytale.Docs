# builtin/adventure/objectives/commands/ObjectiveStartCommand$StartObjectiveLineCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveStartCommand$StartObjectiveLineCommand.java`

## Types

### class `StartObjectiveLineCommand`

```java
public class StartObjectiveLineCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_LINE_NOT_FOUND`  
  _final_
- `Message MESSAGE_GENERAL_FAILED_DID_YOU_MEAN`  
  _final_
- `RequiredArg<String> objectiveLineArg`  
  _final_
- `String objectiveLineId`
- `HashSet<UUID> playerSet`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **method** `public StartObjectiveLineCommand()`
- **ctor** `super("line", "server.commands.objective.start.objectiveLine")`
- **ctor** `translation("server.commands.objective.objectiveLineNotFound")`
- **ctor** `translation("server.general.failed.didYouMean")`

