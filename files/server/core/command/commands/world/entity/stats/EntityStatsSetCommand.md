# server/core/command/commands/world/entity/stats/EntityStatsSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/stats/EntityStatsSetCommand.java`

## Types

### class `EntityStatsSetCommand`

```java
public class EntityStatsSetCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `int entityStatIndex`
- `EntityStatMap entityStatMap`
- `String entityStatName`
- `RequiredArg<String> entityStatNameArg`  
  _final_
- `int newStatValue`
- `float newValueOfStat`
- `RequiredArg<Integer> statValueArg`  
  _final_

#### Methods / Constructors

- **method** `public EntityStatsSetCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(Ref<EntityStore> entity : entities)`
- **ctor** `get(context)`
- **ctor** `getIndex(entityStatName)`
- **ctor** `if(entityStatIndex == Integer.MIN_VALUE)`
- **ctor** `if(entityStatMap == null)`
- **ctor** `intValue()`
- **method** `void setEntityStat(@Nonnull CommandContext context, @Nonnull List<Ref<EntityStore>> entities, int newStatValue, @Nonnull String entityStatName, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `setStatValue(entityStatIndex, newStatValue)`
- **ctor** `super("set", "server.commands.entity.stats.set.desc")`

