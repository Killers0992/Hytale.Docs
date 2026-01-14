# builtin/adventure/objectives/commands/ObjectiveHistoryCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveHistoryCommand.java`

## Types

### class `ObjectiveHistoryCommand`

```java
public class ObjectiveHistoryCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `ObjectiveHistoryData> objectiveDataMap`
- `ObjectiveHistoryComponent objectiveHistoryComponent`
- `ObjectiveLineHistoryData> objectiveLineDataMap`
- `StringBuilder sb`

#### Methods / Constructors

- **ctor** `append("\n")`
- **ctor** `append("\nCompleted objective lines\n")`
- **ctor** `append("\n")`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getObjectiveHistoryMap()`
- **ctor** `getObjectiveLineHistoryMap()`
- **method** `public ObjectiveHistoryCommand()`
- **method** `new StringBuilder("Completed objectives\n")`
- **ctor** `super("history", "server.commands.objective.history")`

