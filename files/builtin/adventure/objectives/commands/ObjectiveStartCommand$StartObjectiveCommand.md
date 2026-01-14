# builtin/adventure/objectives/commands/ObjectiveStartCommand$StartObjectiveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveStartCommand$StartObjectiveCommand.java`

## Types

### class `StartObjectiveCommand`

```java
public class StartObjectiveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `ObjectiveAsset asset`
- `Message MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_NOT_FOUND`  
  _final_
- `Message MESSAGE_GENERAL_FAILED_DID_YOU_MEAN`  
  _final_
- `Objective objective`
- `RequiredArg<String> objectiveArg`  
  _final_
- `String objectiveId`
- `HashSet<UUID> playerSet`

#### Methods / Constructors

- **ctor** `checkTaskSetCompletion(store)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getAsset(objectiveId)`
- **ctor** `if(asset == null)`
- **method** `public StartObjectiveCommand()`
- **ctor** `super("objective", "server.commands.objective.start.objective")`
- **ctor** `translation("server.commands.objective.objectiveNotFound")`
- **ctor** `translation("server.general.failed.didYouMean")`

