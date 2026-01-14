# builtin/buildertools/commands/ContractSelectionCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/ContractSelectionCommand.java`

## Types

### class `ContractSelectionCommand`

```java
public class ContractSelectionCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `OptionalArg<List<Axis>> axisArg`  
  _final_
- `int distance`
- `RequiredArg<Integer> distanceArg`  
  _final_
- `HeadRotation headRotationComponent`
- `ObjectArrayList<Vector3i> objectArrayList`
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "contract" })`
- **method** `public ContractSelectionCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `intValue()`
- **method** `new ObjectArrayList()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("contractSelection", "server.commands.contract.desc")`

