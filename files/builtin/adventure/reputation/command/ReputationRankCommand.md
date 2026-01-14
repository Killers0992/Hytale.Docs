# builtin/adventure/reputation/command/ReputationRankCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/reputation/command/ReputationRankCommand.java`

## Types

### class `ReputationRankCommand`

```java
public class ReputationRankCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `ReputationRank rank`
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
- **ctor** `if(rank != null)`
- **method** `public ReputationRankCommand()`
- **ctor** `super("rank", "server.commands.reputation.check.rank.desc")`

