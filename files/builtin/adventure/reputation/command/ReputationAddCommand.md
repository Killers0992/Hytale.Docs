# builtin/adventure/reputation/command/ReputationAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/reputation/command/ReputationAddCommand.java`

## Types

### class `ReputationAddCommand`

```java
public class ReputationAddCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `int newReputationAmount`
- `Player playerComponent`
- `SingleArgumentType<ReputationGroup> REPUTATION_GROUP_ARG_TYPE`  
  _final_
- `ReputationGroup reputationGroup`
- `RequiredArg<ReputationGroup> reputationGroupIdArg`  
  _final_
- `int value`
- `RequiredArg<Integer> valueArg`  
  _final_

#### Methods / Constructors

- **method** `new AssetArgumentType("server.commands.parsing.argtype.asset.reputationgroup.name", ReputationGroup.class, "server.commands.parsing.argtype.asset.reputationgroup.usage")`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `intValue()`
- **method** `public ReputationAddCommand()`
- **ctor** `super("add", "server.commands.reputation.add.desc")`

