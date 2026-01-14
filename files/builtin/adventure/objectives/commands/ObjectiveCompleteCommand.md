# builtin/adventure/objectives/commands/ObjectiveCompleteCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveCompleteCommand.java`

## Types

### class `ObjectiveCompleteCommand`

```java
public class ObjectiveCompleteCommand extends AbstractCommandCollection
```

#### Fields

- `Set<UUID> activeObjectiveUUIDs`
- `Message MESSAGE_COMMANDS_OBJECTIVE_NO_TASK_FOR_INDEX`  
  _final_
- `Message MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_NOT_FOUND`  
  _final_
- `Message MESSAGE_COMMANDS_OBJECTIVE_TASK_ALREADY_COMPLETED`  
  _final_
- `return null`
- `return null`
- `Objective objective`
- `Objective objective`
- `Objective objective`
- `Objective objective`
- `return objective`
- `RequiredArg<String> objectiveArg`  
  _final_
- `RequiredArg<String> objectiveArg`  
  _final_
- `RequiredArg<String> objectiveArg`  
  _final_
- `ObjectiveDataStore objectiveDataStore`
- `String objectiveId`
- `String objectiveId`
- `String objectiveId`
- `Player playerComponent`
- `int taskIndex`
- `RequiredArg<Integer> taskIndexArg`  
  _final_
- `ObjectiveTask[] tasks`
- `ObjectiveTask[] tasks`
- `ObjectiveTask[] tasks`

#### Methods / Constructors

- **ctor** `checkTaskSetCompletion(store)`
- **ctor** `checkTaskSetCompletion(store)`
- **ctor** `complete(store)`
- **method** `public CompleteObjectiveCommand()`
- **method** `public CompleteTaskCommand()`
- **method** `public CompleteTaskSetCommand()`
- **ctor** `completeTransactionRecords()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(ObjectiveTask task : tasks)`
- **ctor** `for(ObjectiveTask task : tasks)`
- **ctor** `for(UUID objectiveUUID : activeObjectiveUUIDs)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getActiveObjectiveUUIDs()`
- **ctor** `getCurrentTasks()`
- **ctor** `getCurrentTasks()`
- **ctor** `getCurrentTasks()`
- **ctor** `getObjective(objectiveUUID)`
- **ctor** `getObjectiveDataStore()`
- **method** `Objective getObjectiveFromId(@Nonnull Ref<EntityStore> participantRef, @Nonnull String objectiveId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `if(objective == null)`
- **ctor** `if(taskIndex >= tasks.length)`
- **ctor** `if(objective == null)`
- **ctor** `if(tasks == null || tasks.length == 0)`
- **ctor** `if(objective == null)`
- **ctor** `if(tasks == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `intValue()`
- **method** `public ObjectiveCompleteCommand()`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_NOT_FOUND)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_NO_TASK_FOR_INDEX)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_TASK_ALREADY_COMPLETED)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_NOT_FOUND)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_NO_TASK_FOR_INDEX)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_NOT_FOUND)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_NO_TASK_FOR_INDEX)`
- **ctor** `super("complete", "server.commands.objective.complete")`
- **ctor** `super("task", "server.commands.objective.complete.task")`
- **ctor** `super("taskSet", "server.commands.objective.complete.taskSet")`
- **ctor** `super("objective", "server.commands.objective.complete.objective")`
- **ctor** `translation("server.commands.objective.objectiveNotFound")`
- **ctor** `translation("server.commands.objective.noTaskForIndex")`
- **ctor** `translation("server.commands.objective.taskAlreadyCompleted")`

### class `CompleteTaskCommand`

```java
static class CompleteTaskCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Objective objective`
- `RequiredArg<String> objectiveArg`  
  _final_
- `String objectiveId`
- `int taskIndex`
- `RequiredArg<Integer> taskIndexArg`  
  _final_
- `ObjectiveTask[] tasks`

#### Methods / Constructors

- **ctor** `checkTaskSetCompletion(store)`
- **method** `public CompleteTaskCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getCurrentTasks()`
- **ctor** `if(objective == null)`
- **ctor** `if(taskIndex >= tasks.length)`
- **ctor** `intValue()`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_NOT_FOUND)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_NO_TASK_FOR_INDEX)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_TASK_ALREADY_COMPLETED)`
- **ctor** `super("task", "server.commands.objective.complete.task")`

### class `CompleteTaskSetCommand`

```java
static class CompleteTaskSetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Objective objective`
- `RequiredArg<String> objectiveArg`  
  _final_
- `String objectiveId`
- `ObjectiveTask[] tasks`

#### Methods / Constructors

- **ctor** `checkTaskSetCompletion(store)`
- **method** `public CompleteTaskSetCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(ObjectiveTask task : tasks)`
- **ctor** `get(context)`
- **ctor** `getCurrentTasks()`
- **ctor** `if(objective == null)`
- **ctor** `if(tasks == null || tasks.length == 0)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_NOT_FOUND)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_NO_TASK_FOR_INDEX)`
- **ctor** `super("taskSet", "server.commands.objective.complete.taskSet")`

### class `CompleteObjectiveCommand`

```java
static class CompleteObjectiveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Objective objective`
- `RequiredArg<String> objectiveArg`  
  _final_
- `String objectiveId`
- `ObjectiveTask[] tasks`

#### Methods / Constructors

- **ctor** `complete(store)`
- **method** `public CompleteObjectiveCommand()`
- **ctor** `completeTransactionRecords()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(ObjectiveTask task : tasks)`
- **ctor** `get(context)`
- **ctor** `getCurrentTasks()`
- **ctor** `if(objective == null)`
- **ctor** `if(tasks == null)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_OBJECTIVE_NOT_FOUND)`
- **ctor** `sendMessage(ObjectiveCompleteCommand.MESSAGE_COMMANDS_OBJECTIVE_NO_TASK_FOR_INDEX)`
- **ctor** `super("objective", "server.commands.objective.complete.objective")`

