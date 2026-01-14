# builtin/buildertools/commands/SubmergeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/SubmergeCommand.java`

## Types

### class `SubmergeCommand`

```java
public class SubmergeCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<String> fluidItemArg`  
  _final_
- `String fluidItemKey`
- `BlockPattern pattern`
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "flood" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `parse(fluidItemKey)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **method** `public SubmergeCommand()`
- **ctor** `super("submerge", "server.commands.submerge.desc")`

