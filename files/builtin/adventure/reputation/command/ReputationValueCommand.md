# builtin/adventure/reputation/command/ReputationValueCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/reputation/command/ReputationValueCommand.java`

## Types

### class `ReputationValueCommand`

```java
public class ReputationValueCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `SingleArgumentType<ReputationGroup> REPUTATION_GROUP_ARG_TYPE`  
  _final_
- `ReputationGroup reputationGroup`
- `RequiredArg<ReputationGroup> reputationGroupIdArg`  
  _final_

#### Methods / Constructors

- **method** `new AssetArgumentType("server.commands.parsing.argtype.asset.reputationgroup.name", ReputationGroup.class, "server.commands.parsing.argtype.asset.reputationgroup.usage")`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **method** `public ReputationValueCommand()`
- **ctor** `super("value", "server.commands.reputation.check.value.desc")`

