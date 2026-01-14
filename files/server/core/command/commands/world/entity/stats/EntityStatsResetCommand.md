# server/core/command/commands/world/entity/stats/EntityStatsResetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/stats/EntityStatsResetCommand.java`

## Types

### class `EntityStatsResetCommand`

```java
public class EntityStatsResetCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `String entityStat`
- `int entityStatIndex`
- `EntityStatMap entityStatMap`
- `RequiredArg<String> entityStatNameArg`  
  _final_
- `float valueResetTo`

#### Methods / Constructors

- **method** `public EntityStatsResetCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(Ref<EntityStore> entity : entities)`
- **ctor** `get(context)`
- **ctor** `getIndex(entityStat)`
- **ctor** `if(entityStatIndex == Integer.MIN_VALUE)`
- **ctor** `if(entityStatMap == null)`
- **method** `void resetEntityStat(@Nonnull CommandContext context, @Nonnull List<Ref<EntityStore>> entities, @Nonnull String entityStat, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `resetStatValue(entityStatIndex)`
- **ctor** `super("reset", "server.commands.entity.stats.reset.desc")`

