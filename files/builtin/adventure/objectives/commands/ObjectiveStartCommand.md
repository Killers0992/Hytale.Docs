# builtin/adventure/objectives/commands/ObjectiveStartCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveStartCommand.java`

## Types

### class `ObjectiveStartCommand`

```java
public class ObjectiveStartCommand extends AbstractCommandCollection /* */
```

#### Fields

- `ObjectiveAsset asset`
- `Message MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_LINE_NOT_FOUND`  
  _final_
- `Message MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_NOT_FOUND`  
  _final_
- `Message MESSAGE_GENERAL_FAILED_DID_YOU_MEAN`  
  _final_
- `Message MESSAGE_GENERAL_FAILED_DID_YOU_MEAN`  
  _final_
- `Objective objective`
- `RequiredArg<String> objectiveArg`  
  _final_
- `String objectiveId`
- `RequiredArg<String> objectiveLineArg`  
  _final_
- `String objectiveLineId`
- `HashSet<UUID> playerSet`
- `HashSet<UUID> playerSet`

#### Methods / Constructors

- **ctor** `checkTaskSetCompletion(store)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getAsset(objectiveId)`
- **ctor** `if(asset == null)`
- **method** `public ObjectiveStartCommand()`
- **method** `public StartObjectiveCommand()`
- **method** `public StartObjectiveLineCommand()`
- **ctor** `super("start", "server.commands.objective.start")`
- **ctor** `super("objective", "server.commands.objective.start.objective")`
- **ctor** `super("line", "server.commands.objective.start.objectiveLine")`
- **ctor** `translation("server.commands.objective.objectiveNotFound")`
- **ctor** `translation("server.general.failed.didYouMean")`
- **ctor** `translation("server.commands.objective.objectiveLineNotFound")`
- **ctor** `translation("server.general.failed.didYouMean")`

### class `StartObjectiveCommand`

```java
static class StartObjectiveCommand extends AbstractPlayerCommand /* */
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

### class `StartObjectiveLineCommand`

```java
static class StartObjectiveLineCommand extends AbstractPlayerCommand /* */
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

