# builtin/adventure/objectives/commands/ObjectiveCompleteCommand$CompleteTaskCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveCompleteCommand$CompleteTaskCommand.java`

## Types

### class `CompleteTaskCommand`

```java
public class CompleteTaskCommand extends AbstractPlayerCommand /* */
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

