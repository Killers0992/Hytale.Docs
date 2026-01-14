# builtin/adventure/objectives/commands/ObjectiveCompleteCommand$CompleteTaskSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveCompleteCommand$CompleteTaskSetCommand.java`

## Types

### class `CompleteTaskSetCommand`

```java
public class CompleteTaskSetCommand extends AbstractPlayerCommand /* */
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

